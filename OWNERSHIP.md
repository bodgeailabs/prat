# Value semantics and memory management

**Assigning a value gives you an independent value.** If you change one
list, the other keeps its contents.

```prat
let a = [1, 2, 3]
let b = a

b.append(4)

print(a)
print(b)
```

The output is always

```text
[1, 2, 3]
[1, 2, 3, 4]
```

The rule works in both directions. Appending to `a` later leaves `b`
alone. Both names remain usable.

## The rule goes all the way down

`const` keeps a value read-only. Use `let` for a value you want to edit.
You can start with a read-only value and make an editable version.

```prat
struct Playlist {
    name: String
    tracks: List[String]
}

const original = Playlist { name: "Side A", tracks: ["Intro"] }
let extended = original
extended.tracks.append("Encore")
```

`original.tracks` still contains only `"Intro"`. Calling
`original.tracks.append("Encore")` directly would be a compile-time error.
The same independence applies to ordinary data nested in maps, lists,
arrays, structs and enum variants.

## Passing and returning values

A function can read a value and return an updated version. The caller
keeps the original and decides whether to replace it.

```prat
fn add_track(playlist: Playlist, track: String) -> Playlist {
    let updated = playlist
    updated.tracks.append(track)
    return updated
}

const live = add_track(original, "Encore")
```

Here `original` still has one track and `live` has two. Returning a local
value is safe. Prat manages its storage. If a caller wants to update
an existing `let` binding, it can write `current = add_track(current, track)`.

## Deferred work keeps its inputs

An [effect function](SYNTAX.md#immediate-and-deferred-calls) receives
the values of its arguments when the computation is built.

```prat
effect fn track_count(playlist: Playlist) -> Int {
    return playlist.tracks.length
}

let queue = original
const pending = track_count(queue)
queue.tracks.append("Encore")
const count = run pending
```

`count` is one. Running the body later does not change which playlist
it received. A new call to `track_count(queue)` would see two tracks.

## Capturing a binding

A [closure](FUNCTIONS.md#a-cpu-monitor-reloads-its-settings) keeps access
to the binding it names. If it reads `limit`, it sees updates to `limit`.
Writing `const original = limit` creates a separate binding with the
current value. A closure that reads `original` keeps that threshold.

Copying a function preserves its captured bindings. Two copies of a
counter function can update the same count. If a closure outlives its
enclosing call, Prat keeps the bindings it needs alive. The usual
[cleanup rules](FUNCTIONS.md#keeping-a-resource-alive) still apply to
resources those bindings refer to.

## Sharing data between tasks

Two tasks can start with the same batch of CPU samples. Each can work
on its own version without affecting the other or the caller. The
runtime can share storage while both tasks only read it. Under
[structured concurrency](CONCURRENCY.md#structured-concurrency), the
parent waits for both children to clean up, including on cancellation.

## Resources and external state

A reader connected to PostgreSQL can observe changes to the database.
Passing that reader to a deferred operation selects the reader now. The
query runs later and can see records written in the meantime. Assigning
a reader never implies duplicating the database.

A handle identifies a resource. Assigning it to another name preserves
that identity, even when the handle is a field inside a struct. The
resource determines which operations can run concurrently. For example,
two tasks can increment one atomic counter, but the compiler rejects
concurrent reads through the same file cursor. See [shared resources
and cleanup](RESOURCES.md) for the rules and examples.

## What does an assignment cost?

Independent values are the language guarantee. **Copy-on-write is one
possible implementation.** Two lists could initially share storage.
When one changes, the runtime can separate the storage needed for that
write. If only one list still uses the storage, it can often update
in place. A write to a large shared list could require a large allocation.

Consider a streaming JSON filter. Keeping one field from a record must
preserve its bytes when the next record arrives. The implementation
could copy the field or retain the original storage. Retaining a large
record for one small field can be expensive too. Tooling should show
where allocations happen, how much data is copied and what keeps
storage alive.

The draft leaves storage layout, reference counting and reclamation
strategies open. A programmer should be able to predict the output of
every example here without knowing which strategy the compiler chose.
