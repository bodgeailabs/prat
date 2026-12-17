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
of the parameters belong to the implementation. Omit the arrow for a
function with no result. For example, [`greet`](SYNTAX.md#immediate-and-deferred-calls)
has type `fn(String)`.

Functions can be assigned, passed as arguments, stored in a collection
or returned by another function. A callback is just a function someone
else will call. An argument of type `fn(Request) -> Response | StoreError`
would be a mistake here. The caller of `dispatch` expects a `Response`
on every path, so the handler has to deal with the error first.

## Building the registration handler

The [route table](STDLIB.md#a-route-table) wants a function that takes
one `Request`. The application already chose a store and a mailer at
startup. A **closure** is a function that keeps the values it needs from
the surrounding code. Here those values are `users` and `mailer`.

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
