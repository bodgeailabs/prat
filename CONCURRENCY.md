# Concurrency, parallelism and cancellation

A Gobby inbox shows recent conversations and an unread badge. After
the request has permission to read the inbox, both lookups can start.
Neither needs the other's result.

## Structured concurrency

**A parent cannot finish while any of its children are still running.**
Every task belongs to a scope. That scope waits for its children to
finish and release their resources, even on an early return. Children
follow the same rule for their own children. Prat has no detached tasks.

The request owns the inbox load, which owns both reads. A typed error
from one read leaves the other running. Cancelling the request asks both
reads to stop. The request waits for cleanup in either case.

Work that needs to outlive a request belongs to a longer-lived owner.
For example, a registration handler can enqueue a welcome email. An
application-owned worker processes the queue, and the application waits
for that worker when it shuts down.

The same rule applies to child processes launched through Prat's process
API. The owning scope waits for the process to exit and collects its exit
status. On cancellation, it requests termination and still waits for exit.
The platform-specific details of stopping a process tree remain open.

Lifetime and concurrent access are separate checks. A file can stay
open for both tasks and still have a single cursor. Prat rejects
[concurrent reads through that cursor](RESOURCES.md#one-cursor-two-names)
at compile time, including when the tasks use different names for it.

## Where the work starts

Both lookups are [deferred functions](SYNTAX.md#immediate-and-deferred-calls).
The application passes its stores as ordinary arguments.

```prat
effect fn load_conversations(id: UserId, messages: Messages) -> List[Thread] | MessageError {
    return messages.recent(id)
}

effect fn unread_count(id: UserId, notifications: Notifications) -> Int | CountError {
    return notifications.unread(id)
}
```

Building these computations doesn't start a query. With two separate
`run` expressions, the second read waits for the first to finish.

```prat
const threads = run load_conversations(id, messages)
const unread = run unread_count(id, notifications)
```

If the queries take 80 ms and 30 ms, their sequential time is about
110 ms. With independent connections and full overlap, the same reads
could finish in about 80 ms. A single connection that serialises queries
can still take 110 ms.

## One computation for two reads

```prat
const inbox = load_conversations(id, messages)
const count = unread_count(id, notifications)
const work = together(inbox, count)
const (threads, unread) = run work
```

The first three lines build a computation. At `run`, both reads can
start. The parent waits for both. The pair always follows argument
order. The parentheses on the last line unpack the pair into two names.

Both arguments to `together` must be computations. Passing
`run unread_count(id, notifications)` would supply an already computed
value. The compiler should point to that inner `run` and suggest removing
it.

Once the pair is unpacked, the compiler knows the type of each name.

- `threads` has type `List[Thread] | MessageError`.
- `unread` has type `Int | CountError`.

An error is a value. If the count fails, the conversation query keeps
running. If both fail, the caller receives both errors. Here the inbox
requires the conversations and can do without the badge.

```prat
enum InboxView {
    WithBadge(List[Thread], Int)
    WithoutBadge(List[Thread])
}

effect fn load_inbox(
    id: UserId,
    messages: Messages,
    notifications: Notifications
) -> InboxView | MessageError {
    const inbox = load_conversations(id, messages)
    const count = unread_count(id, notifications)
    const (threads, unread) = run together(inbox, count)

    if threads is MessageError {
        return threads
    }

    if unread is CountError {
        return WithoutBadge(threads)
    }
    return WithBadge(threads, unread)
}
```

Here `WithoutBadge` and `WithBadge` are variants of the application's
inbox view. Showing zero would imply the count succeeded. If both reads
fail, the first branch deliberately gives the conversation error priority.

## Cancelling a request

The request handler owns cancellation. The server
knows when the connection closes. The inbox code only knows how to load
an inbox.

A count error means the inbox can still show conversations. A disconnect
means the client no longer wants the inbox. Give the request a stop signal
and wrap the whole computation once.

```prat
effect fn handle_inbox(
    id: UserId,
    messages: Messages,
    notifications: Notifications,
    stop: StopToken
) -> InboxView | MessageError | Cancelled {
    const work = load_inbox(id, messages, notifications)
    return run cancellable(work, stop)
}
```

The server signals `stop` when the client disconnects. The wrapper
connects that signal to its child tasks, including both reads started
by `together`. Only the handler takes a token. A caller who runs
`load_inbox` directly has no token to supply.

The wrapper adds `Cancelled` to its result type. The handler explicitly
forwards that outcome with `return`. Cancellation can stop a task before
its next statement. This is a separate runtime behaviour from returning
a typed error, which always leaves sibling work alone.

### Proposed rules for stopping work

- If the signal is already set when the wrapper runs, return `Cancelled`
  without starting either read.
- While the request is running, signal every unfinished child. A completed
  count and a pending conversation query leave only the query to stop.
- Cancellation is cooperative. A cancellable I/O operation can stop at a
  wait. Long computations need points where they check for cancellation.
  A blocking operation may have to finish first.
- Wait for children to stop or finish and release their resources before
  delivering `Cancelled`. A stop request gives no guarantee of an
  immediate return.
- The first outcome accepted by the wrapper wins. Once it accepts normal
  completion, a later stop signal cannot replace the result. Once it
  accepts cancellation, it waits for cleanup and discards late results.

For example, if a database driver cannot interrupt a query, the wrapper
waits for the query to finish and the connection to be released. The
caller then receives `Cancelled`. A system that needs a hard deadline
would also need a timeout enforced by the database or driver.

A cancelled write may already have reached a remote server. Cancellation
cannot undo it. The [registration example](EFFECTS.md#what-can-we-safely-retry)
shows why a caller may have to check the outcome before retrying.

## Using more than one core

The inbox can make progress on one read while the other waits for I/O.
That is concurrency. A CPU monitor analysing four independent batches
of recorded samples can also use several cores simultaneously. That is
parallelism.

Use a standard library operation for collections
of CPU work. Here `summarise` takes one batch and returns one summary.

```prat
const work = parallel_map(batches, summarise, workers=4)
const summaries = run work
```

For 10,000 batches, this call asks for at most four active workers. The
runtime can use fewer and share a pool across requests. The limit applies
to this call. It neither reserves four cores nor caps the whole server.
The result at index zero belongs to the first batch, even if another
batch finishes first. Collecting all the summaries still uses memory
proportional to the number of batches.

Use `together` when the operations are individually named and may return
different types. Use `parallel_map` when the same function runs over many
inputs and the caller wants a bound on active work. The
[named argument](SYNTAX.md#named-arguments-and-defaults) `workers=4`
makes that bound visible at the call site.

The compiler must reject workers that would write to the same memory
without synchronisation. In this example each worker reads its own batch
and returns its own summary. With [value semantics](OWNERSHIP.md#sharing-data-between-tasks),
each worker can edit a local version without changing another worker's input.

## Concurrent access to captured bindings

Two tasks can read the same [captured binding](FUNCTIONS.md#updating-an-outer-binding).
If either task can write to it while the other reads or writes it,
the compiler must reject the unsynchronised access.

```prat
fn record_pair() -> Int {
    let count = 0

    effect fn increment() -> Int {
        count += 1
        return count
    }

    const left = increment()
    const right = increment()
    const (a, b) = run together(left, right)
    return count
}
```

Creating `left` and `right` is safe. Reject `run together(left, right)`
because both computations can update the same `count`. The diagnostic
should point to the shared declaration, the write in `increment` and
the call that allows the two writes to overlap.

Running `const a = run left` followed by `const b = run right` is safe
and leaves `count` at two. For concurrent increments use an
[atomic counter](RESOURCES.md#one-counter-for-two-tasks). The same checks
apply to callbacks passed to `parallel_map` and to web handlers that
can serve several requests at once.

## How to test the rules

Use controllable test readers with explicit signals. The tests should
verify order and cleanup without relying on the speed of the machine.

| Scenario | Expected observation |
| --- | --- |
| Build the inbox computation and leave it unrun | Neither reader starts. |
| Block each read until both have started | Both reach the barrier if resources are available. |
| Release the count first | The count still occupies the second result slot. |
| Make both readers return errors | The pair contains both errors. The inbox returns the conversation error. |
| Make only the count fail | The inbox shows the conversations without a badge. |
| Return a count of zero | The inbox shows the badge with zero. |
| Signal cancellation before starting the wrapper | Neither read starts. The handler returns `Cancelled`. |
| Disconnect after the count finishes | Only the conversation read still needs to stop. |
| Pause a child during cleanup | The parent cannot finish until cleanup completes. |
| Cancel a request while a grandchild is running | Cancellation reaches the grandchild. The request waits for its cleanup. |
| Cancel a scope running a child process | The scope waits for exit and collects the exit status. |
| Shut down the application with an active email worker | Shutdown waits for the worker to finish or stop and clean up. |
| Submit ten batches with a limit of four | At most four workers are active, and results keep input order. |
| Two tasks read the same captured threshold | Allow both reads. |
| One task changes the threshold while another can read it | Reject the overlap at compile time. |
| Two copies of a closure increment the same captured `let` concurrently | Reject both writes running together, even through different names. |
