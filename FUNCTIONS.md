# Functions as values and closures

In `get("/health", health)`, the second argument is a function.
Writing `health(request)` calls it and produces a response. The router
needs the function so it can supply a different request each time.

## Function types

```prat
type Handler = fn(Request) -> Response

fn dispatch(request: Request, handler: Handler) -> Response {
    return handler(request)
}

const check: Handler = health
const response = dispatch(request, check)
```

Here `health` comes from the [route table](STDLIB.md#a-route-table)
and `request` is the incoming request. `Handler` is an ordinary
[type alias](SYNTAX.md#structures-enums-and-aliases). A function type
lists the parameter types in order and the result after `->`. The names
of the parameters belong to the declaration. Omit the arrow for a
function with no result. For example, [`greet`](SYNTAX.md#immediate-and-deferred-calls)
has type `fn(String)`.

Functions can be assigned, passed as arguments, stored in a collection
or returned by another function. A callback is just a function someone
else will call. An argument of type `fn(Request) -> Response | StoreError`
would be a mistake here. The caller of `dispatch` expects a `Response`
on every path, so the handler has to deal with the error first.

### Names and defaults on function values

**Proposed rule.** Use names and defaults when calling a declaration
directly. When calling through a function value, supply every argument
in order. Consider the [CPU monitor](SYNTAX.md#named-arguments-and-defaults).

```prat
const classify: fn(Float, Float) -> String = status
assert_equal(classify(0.85, 0.80), "busy")
```

The type of `classify` promises two `Float` parameters. Another function
with that type could use different parameter names and have no defaults.
Reject `classify(0.85)` and `classify(0.85, limit=0.80)`. For a callback
that always uses the default, wrap the direct call.

```prat
fn standard_status(load: Float) -> String {
    return status(load)
}
```

`standard_status` fits `fn(Float) -> String`. The compiler can check
the call inside it against the declaration of `status`.

## Building the registration handler

The [route table](STDLIB.md#a-route-table) wants a function that takes
one `Request`. The application already chose a store and a mailer at
startup. A **closure** is a function that keeps access to the bindings it
uses from the surrounding code. Here it captures `users` and `mailer`.

Assume the application has a helper `read_email(request)` that returns
`Email | InvalidEmail`. It checks the request body and validates the
address. The other two helpers are the existing [registration function](EFFECTS.md#explicit-returns-and-local-handling)
and [response mapping](STDLIB.md#returning-a-response).

```prat
fn registration_handler(users: Users, mailer: Mailer) -> Handler {
    fn handle(request: Request) -> Response {
        const email = read_email(request)
        if email is InvalidEmail {
            return json(400, {"error": "invalid_email"})
        }

        const result = register(email, users, mailer)
        return registration_response(result)
    }

    return handle
}
```

At startup, `registration_handler(users, mailer)` returns `handle`.
No request has arrived, so the application has made no writes and sent
no mail. The router can call that same handler many times. Each call gets
a fresh `request` and its own locals. An invalid address returns from
`handle` before either dependency is used.

A test can build a second handler with an in-memory store and a refusing
mailer. Both handlers have the same type. Each uses the dependencies
chosen when it was built.

## A short callback

The CPU monitor can pass a rule to a helper that counts samples.
For a short rule, omit the function name and write the body at the call site.

```prat
fn count_if(samples: List[Float], matches: fn(Float) -> Bool) -> Int {
    let count = 0
    for sample in samples {
        if matches(sample) {
            count = count + 1
        }
    }
    return count
}

const readings = [0.42, 0.90, 0.96]
const busy = count_if(readings, fn(load: Float) -> Bool {
    return load >= 0.9
})
```

`busy` is two. Each `return` in the callback answers one question about
one sample. The loop continues until `count_if` has checked all three.
The same rule holds for named and anonymous functions. A `return` belongs
to the innermost function containing it.

### What the compiler infers

The compiler infers `List[Float]` for `readings` and `Int` for `busy`.
The callback still declares `load: Float` and `-> Bool`. The compiler
checks that signature against `matches`. Moving the callback into its
own binding keeps the same signature.

```prat
const is_busy = fn(load: Float) -> Bool {
    return load >= 0.9
}

assert_equal(count_if(readings, is_busy), 2)
```

| Change | What the compiler should explain |
| --- | --- |
| Write `fn(load) -> Bool` | The parameter needs a type. Suggest `load: Float` from `matches` at the call site. |
| Write `fn(load: Float)` and return a comparison | A function without a result annotation cannot return a value. Suggest `-> Bool`. |
| Supply `fn(load: Float) -> String` | The callback returns `String` where `count_if` expects `Bool`. |

[Generic arguments](GENERICS.md#a-function-that-works-for-any-element-type)
can still be inferred at a call. For example, `first(readings)` infers
`T` as `Float` from the list. The declaration of `first` already states
how its parameter and result depend on `T`.

## A CPU monitor reloads its settings

**A closure reads the current value of a captured binding.** The machine
stays at 80% load while the operator lowers the alert threshold from
90% to 70%.

```prat
fn monitor() {
    let limit = 0.90

    fn busy(load: Float) -> Bool {
        return load >= limit
    }

    print(busy(0.80))
    limit = 0.70
    print(busy(0.80))
}

monitor()
```

The first call prints `false` because `0.80` is below `0.90`. The
assignment updates the same `limit` that `busy` reads. The second call
prints `true` because the threshold is now `0.70`.

### Keeping the original limit

For a comparison against the original settings, give that value its
own name before the reload.

```prat
fn monitor() {
    let limit = 0.90
    const original = limit

    fn busy_at_start(load: Float) -> Bool {
        return load >= original
    }

    limit = 0.70
    print(busy_at_start(0.80))
    print(limit)
}

monitor()
```

This prints `false` and `0.70`. The [assignment](OWNERSHIP.md) gave
`original` the value `0.90`. The closure reads `original`, which stays
read-only. Trying to assign to `original` inside the closure is a
compile-time error.

### When the monitor needs to keep a rule

Suppose we also want to replay a sample against yesterday's settings.
Build a function for each threshold. Keep the old one for comparison.

```prat
type Alert = fn(Float) -> Bool

fn alert_at(limit: Float) -> Alert {
    fn busy(load: Float) -> Bool {
        return load >= limit
    }

    return busy
}

fn monitor() {
    let current = alert_at(0.90)
    const previous = current
    current = alert_at(0.70)

    print(previous(0.80))
    print(current(0.80))
}

monitor()
```

The first rule still returns `false`. The second returns `true`.
Each call to `alert_at` has its own `limit`. These examples treat
parameters as read-only, like `const` bindings. Replacing the function
in `current` leaves `previous` available for the replay.

## Updating an outer binding

A closure can update a captured `let`. The same rules apply to named
and anonymous functions. No extra declaration is needed.

```prat
fn count_requests() -> Int {
    let count = 0

    fn increment() {
        count = count + 1
    }

    increment()
    increment()
    return count
}
```

Each call to `count_requests()` returns `2`. Both calls to `increment`
update the enclosing function's `count`. A new call to `count_requests`
creates a fresh binding.

Passing `increment` to a helper or assigning `const bump = increment`
preserves access to that same `count`. The `const` keeps `bump` fixed.
It cannot change which operations the function performs. The compiler
tracks the write through both names and [rejects conflicting concurrent
calls](CONCURRENCY.md#concurrent-access-to-captured-bindings).

## Immediate and deferred functions

The [login check](EFFECTS.md#running-a-lookup) builds a computation.
Its type keeps both that fact and the possible error visible.

```prat
type LoginCheck = effect fn(UserId, UserReader) -> Bool | StoreError

const check: LoginCheck = login_allowed
const pending = check(id, reader)
const decision = run pending
```

`check` can be called with another ID. `pending` already has its ID and
reader. Only `run pending` performs the lookup. The result is still
`Bool | StoreError`. An immediate callback and a deferred callback with
the same inputs and result cannot stand in for one another. The caller
would have to change when it uses `run`.

An ordinary `fn` can perform I/O. The compiler tracks operations through
calls to function values, including calls through a type alias. Creating
the registration handler captures its dependencies. Invoking it may write
to a database and send mail. If the exact callback is unknown, report
the possible effects [conservatively](EFFECTS.md#checks-at-the-boundary).

For a deferred closure, [arguments keep their values](OWNERSHIP.md#deferred-work-keeps-its-inputs)
when the computation is built. A captured binding is read when the body
reaches that read during `run`.

```prat
fn check_reload() -> Bool {
    let limit = 0.90

    effect fn changed(previous: Float) -> Bool {
        return limit != previous
    }

    const pending = changed(limit)
    limit = 0.70
    return run pending
}
```

`check_reload()` returns `true`. The argument `previous` is `0.90`.
The captured `limit` is `0.70` by the time the comparison runs.

## Keeping a resource alive

A closure that keeps a handle still uses the [same resource](RESOURCES.md).
A registration handler can observe a user created after the handler was
built. Its store still talks to the same database. The application owns
the pool and keeps it open [until the server stops](RESOURCES.md#one-pool-for-the-server).

A file shows why the lifetime check has to follow the function value.
This example should fail to compile.

```prat
type ReadLine = fn() -> Maybe[String] | FileError

fn make_reader(path: String) -> ReadLine | FileError {
    const file = open(path)
    if file is FileError {
        return file
    }
    defer file.close()

    fn next() -> Maybe[String] | FileError {
        return file.read_line()
    }

    return next
}
```

On the success path, `return next` hands the caller a function that
needs `file`. The deferred close would run before the caller could use
that function. Point to the return, the use of `file` in `next` and the
scheduled close. Calling `next()` before leaving the block is safe.
To return the first line instead, change the result type to
`Maybe[String] | FileError` and write `return next()`.

Even while the file is open, passing two copies of `next` to concurrent
workers would still advance [one cursor](RESOURCES.md#one-cursor-two-names).
Reject overlapping calls through either copy. The same check applies
when a router can call a handler concurrently. If the compiler cannot
establish that the captured resources support concurrent access, the
handler cannot be used that way.
