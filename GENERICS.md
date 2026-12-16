# Generics, traits and composition

A generic function describes a relationship between types. A trait
says which operations a value must support. Composition lets us build
new behaviour by putting existing values to work together.

## A function that works for any element type

```prat
fn first[T](items: List[T]) -> Maybe[T] {
    return items.get(0)
}

const number = first([10, 20])
const name = first(["Sam", "Jo"])
const missing = first[String]([])
```

The compiler can work out `T` from the elements in the first two calls.
The result types are `Maybe[Int]` and `Maybe[String]`. The third call
supplies `String` explicitly because the empty list gives no clues.
It returns `None`.

A call like `const answer = first([])` deserves a precise diagnostic.
The compiler should name the unknown element type and show where to
supply it. The proposed alternative is a result annotation, as in
`const answer: Maybe[Int] = first([])`.

## Carrying a type through a page of results

The same square brackets work on structs and on [enums such as
`Maybe[T]`](SYNTAX.md#optional-values).

```prat
struct Page[T] {
    items: List[T]
    next: Maybe[String]
}

fn first_on_page[T](page: Page[T]) -> Maybe[T] {
    return first(page.items)
}
```

Passing a `Page[User]` gives back a `Maybe[User]`. A `Page[Thread]`
gives back a `Maybe[Thread]`. Both use a string cursor. Only the
element type varies.

## A trait describes behaviour

Suppose a queue needs to pick the higher priority of two jobs. The
selection rule only needs to know how to ask for a rank.

```prat
trait Ranked {
    fn rank() -> Int
}

struct Job {
    name: String
    priority: Int
}

impl Ranked for Job {
    fn rank(self) -> Int {
        return self.priority
    }
}
```

The trait lists what a caller can do. The `impl` block says how a
particular type does it. In `job.rank()`, the implementation receives
`job` as `self`. The caller supplies no extra argument.

Conformance is explicit. A type with a method called `rank` must declare
an implementation of `Ranked` to qualify. The compiler checks each
required method at the implementation, including its parameters, result
type and whether it runs immediately or builds a deferred computation.

The same rule applies to the [user repository](SERVICES.md). Ordinary
data and application dependencies use the same `trait` and `impl` keywords.
The application still passes a concrete reader as an argument.

## When to name a type parameter

**Proposed constraint syntax.** Write `T: Ranked` to say that `T` must
implement `Ranked`.

```prat
fn best[T: Ranked](a: T, b: T) -> T {
    if a.rank() >= b.rank() {
        return a
    }
    return b
}

const backup = Job { name: "Backup", priority: 2 }
const restore = Job { name: "Restore", priority: 8 }
const next = best(backup, restore)
```

The compiler infers `T` as `Job`. The result is a `Job`, so the caller
can read `next.name` and get `"Restore"`. Inside `best`, however, the
compiler only permits operations guaranteed by the constraint. Replacing
`a.rank()` with `a.priority` would make the function depend on a field
that other implementations might lack.

Use a plain trait parameter such as `reader: UserReader` when any
implementation will do. Name the type when the **same** type must appear
in more than one place. Two separate parameters of type `Ranked` could
accept different implementations. Repeating `T` in `best` requires one
concrete type for both arguments and the result.

## Composition by delegation

Suppose we want to count user lookups in a test. Put the existing
reader and an [atomic counter](RESOURCES.md#one-counter-for-two-tasks)
in a struct. Give the struct its own implementation of `UserReader`.

```prat
struct CountingReader[R] {
    inner: R
    calls: Atomic[Int]
}

impl[R: UserReader] UserReader for CountingReader[R] {
    fn load(self, id: UserId) -> User | StoreError {
        self.calls.add(1)
        return self.inner.load(id)
    }
}
```

The proposed `impl[R: UserReader]` restricts this implementation to
wrappers whose inner value is a reader. The wrapper counts attempts,
including failed ones. It forwards the original result unchanged.

```prat
test "building a check performs no reads" {
    const id = UserId(42)
    const user = User { id: id, name: "Sam", status: Active }
    const memory = MemoryUsers { rows: {id: user} }
    const calls = Atomic[Int](0)
    const reader = CountingReader { inner: memory, calls: calls }

    const check = check_access(id, reader)
    assert_equal(calls.load(), 0)
    const allowed = run check
    assert_equal(allowed, true)
    assert_equal(calls.load(), 1)
}
```

The compiler can infer `CountingReader[MemoryUsers]` from the fields.
The test sees the same counter as the wrapper because `Atomic[Int]` is
a shared handle. The same wrapper works around `PostgresUsers` without
changing either reader or the login logic. The extra counter operation
should be visible to effect tracking.

## Checks for a future compiler

| Change | Expected result |
| --- | --- |
| Call `first[String]([1, 2])` | Reject integer elements where the caller specified strings. |
| Give two jobs the same priority | `best` returns the first job. |
| Pass a job and a different ranked type to `best` | Explain that the two arguments disagree about `T`. |
| Omit `rank` from `impl Ranked for Job` | Point to the missing method at the implementation. |
| Pass a wrapper around a string to `check_access` | Explain that `String` lacks a `UserReader` implementation. |
| Look up an absent ID through the counting reader | Return `UnknownUser(id)` and count one attempt. |

The [cross-package implementation proposal](MODULES.md#implementing-a-trait-from-another-package)
explains where an `impl` can live. The dispatch strategy for plain trait
parameters and the spelling of multiple constraints remain open.
