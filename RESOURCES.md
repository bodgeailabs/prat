# Shared resources and cleanup

**A handle is a value that identifies a resource.**
Assigning a list gives you an [independent list](OWNERSHIP.md). Assigning
a file handle gives you access to the same open file, including its current
position. Making a second name never opens a second file.

`const` keeps the handle fixed. Reading from the file can still advance
the cursor, just as calling a database through a `const` reader can issue
a query. The compiler tracks these operations as effects.

| What gets assigned | What the two names can observe | Concurrent use |
| --- | --- | --- |
| `List[Int]` | Each keeps its own contents | Each task can edit its own version. |
| `File` | One open file and one cursor | Reads that advance the same cursor must run in sequence. |
| `PgPool` | One set of connections | The pool coordinates access for callers. |
| `Atomic[Int]` | One counter | Each increment is indivisible. |

The type and method names in these examples are illustrative. The design
uses explicit `defer` for cleanup and rejects concurrent use of a shared
file cursor at compile time. The detailed cleanup rules below are proposals.

## Closing a file

```prat
fn first_line(path: String) -> Maybe[String] | FileError {
    const file = open(path)
    if file is FileError {
        return file
    }
    defer file.close()

    return file.read_line()
}
```

If opening fails, the function returns before registering any cleanup.
Once opening succeeds, `defer` records which file to close. The call to
`read_line` can produce a line, `None` at the end of the file, or a read
error. In every case, the function evaluates the return value, closes
the file and then hands the result to its caller.

### Proposed scope rules

- Register cleanup when execution reaches `defer`. Evaluate its receiver
  and arguments once at that point. Invoke the operation on scope exit.
- Use the enclosing braced block. A `defer` inside a loop body runs at
  the end of each iteration, including on an early exit.
- Run cleanups exactly once in reverse registration order. A file opened
  before a reader that uses it stays open until the reader is finished.
- On cancellation, stop and join children using the resource before
  cleaning it up. The parent waits for cleanup to finish.
- Protect the handoff from a successful `open` to its `defer`. If a stop
  request arrives between them, register the close before honouring it.
  The compiler should reject a cancellation point in that gap.
- This example assumes a read-only file with an infallible release
  operation. For buffered writes, explicitly check a fallible `finish()`
  before release. A deferred call that would silently discard a typed
  error should be rejected. How to combine two failures during cleanup
  remains open.

The compiler should reject a missing cleanup path, a second close of
the same resource or a use after close. A helper can use a handle passed
by its caller without taking responsibility for closing it. The precise
rules for returning a newly opened resource remain open.

## One cursor, two names

Suppose `next_line` is a deferred read. Building two reads is safe.
If both ran together, scheduling would decide which task got the first
line.

```prat
effect fn next_line(file: File) -> Maybe[String] | FileError {
    return file.read_line()
}

const other = file
const first = next_line(file)
const second = next_line(other)
const lines = run together(first, second)
```

The last line is a **compile-time error**. The diagnostic should identify
both calls and the assignment that connects them to the same cursor.
The same rule applies when helpers hide the reads. If the compiler can't
establish independent cursors, it must reject overlapping cursor access.

For successive lines, write `run first` and then `run second`. For
independent byte ranges, use separate cursors or an operation that
leaves the cursor untouched.

```prat
effect fn chunk(file: File, offset: Int) -> Bytes | FileError {
    return file.read_at(offset, 4096)
}

const (header, body) = run together(chunk(file, 0), chunk(file, 4096))
```

This assumes the file supports concurrent reads at explicit offsets.
Each result retains its own possible error. The resource must remain
open until both reads have finished. Returning a deferred read that
will use the file after its scheduled close must be rejected.
The same check applies to a [closure that keeps a file handle](FUNCTIONS.md#keeping-a-resource-alive).

## One pool for the server

The application opens a pool at startup. It passes a reader into the
server using [ordinary arguments](SERVICES.md).

```prat
fn serve(config: Config) -> ExitCode | ConnectError | ServerError {
    const pool = connect(config)
    if pool is ConnectError {
        return pool
    }
    defer pool.close()

    const users = PostgresUsers { pool: pool }
    return run serve_requests(users)
}
```

Every request can use the same pool. The pool coordinates access to its
connections. A single connection checked out from it may have stricter
rules. On shutdown, the server finishes or cancels its request tasks
before the application closes the pool.

## One counter for two tasks

A progress counter deliberately shares state. A proposed library type,
`Atomic[Int]`, makes that choice visible.

```prat
effect fn record_completion(counter: Atomic[Int]) -> Int {
    return counter.add(1)
}

const completed = Atomic[Int](0)
const left = record_completion(completed)
const right = record_completion(completed)
const (a, b) = run together(left, right)
const total = completed.load()
```

Assume `add` returns the new value. One task returns one and the other
returns two. Either task can finish first. After both finish, `total`
is always two. It is an ordinary integer, so later increments leave it
unchanged. If each task read zero and then stored one, an increment
would be lost.

## Checks for a future compiler and runtime

| Scenario | Expected result |
| --- | --- |
| Opening a file fails | Return the open error and attempt no close. |
| Cancellation arrives as opening succeeds | Register the close, then clean up exactly once. |
| Reading fails after a successful open | Close once before returning the read error. |
| Two deferred closes refer to the same file | Reject the second registration. |
| Two concurrent readers share a cursor through an alias | Reject the overlap before execution. |
| A deferred read escapes a block that closes its file | Reject the escape. |
| Cancellation arrives during two independent reads | Both children finish cleanup before the file closes. |
| One request finishes while another still uses the pool | The pool remains open. |
| Two tasks each increment the same counter once | The final count is two. |
