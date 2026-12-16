# The Prat standard library

**A fresh install should be enough to build a web application. A program
that prints a greeting should be oblivious to the web framework.**

Prat ships a full web framework as ordinary library modules under `std`.
The toolchain supplies them alongside the compiler. An import works
offline and needs no entry in `prat.toml` or `prat.lock`. The module names
and individual APIs below are proposals.

## The prelude

Every file starts with a small set of names called the prelude.

| Available without an import | Names |
| --- | --- |
| Everyday values | `Bool`, `Int`, `Float`, `String`, `Bytes` and the [fixed-width numbers](SYNTAX.md#everyday-types) |
| Collections | `List`, `Array`, `Map`, `Set` |
| Optional values | `Maybe`, `Some`, `None` |
| Output and basic checks | `print`, `assert`, `assert_equal` |

```prat
fn greet(name: String) {
    print("Hello, {name}")
}

greet("Sam")
```

Everything else in the library uses [ordinary imports](MODULES.md).
For example, the [file example](RESOURCES.md#closing-a-file) needs the
first import below. The [inbox](CONCURRENCY.md#one-computation-for-two-reads)
needs the second.

```prat
from std.fs import open, FileError
from std.task import together
```

`run` and `defer` are language syntax. `together` is a function. Making
`print` available everywhere doesn't give it special treatment either.
The compiler still tracks output through calls to `greet`.

## What ships with Prat

Use the [three programs](PHILOSOPHY.md#three-programs-we-ought-to-be-able-to-write)
to decide where the library should stop.

| Program | Supplied by Prat | Left to the application or packages |
| --- | --- | --- |
| HTTP API | `std.http` for client and server, `std.json` for data, `std.web` for the framework | Registration policy, database drivers and mail providers |
| CPU monitor | `std.system` for counters, `std.time` for timing, `std.terminal` for display, `std.task` for cancellation | Sampling policy, utilisation calculations and layout |
| JSON filter | `std.io` for pipes, `std.fs` for files, `std.json` for streaming reads and writes | Query syntax, evaluation and deciding when to buffer results |

The monitor should be able to take recorded samples and a simulated
clock as [ordinary arguments](SERVICES.md). A terminal session should
support [deferred cleanup](RESOURCES.md#closing-a-file) on cancellation.

The filter should be able to emit its first result while the input pipe
is still open. Selecting one field per record needs space for the current
record and output buffers. Sorting the entire input requires the query
engine to choose where to store it. A missing field (`None`) stays
distinct from an explicit null (`Some(JsonNull)`).

## The web framework

The framework should cover the trip from an incoming request to a tested
response. Keep each part independently useful.

| Proposed import path | What it supplies |
| --- | --- |
| `std.http` | Requests, responses, an HTTP client and a server for custom handlers |
| `std.web` | Route tables, path parameters, middleware and server shutdown |
| `std.web.json` | JSON request bodies and responses using `std.json` |
| `std.web.forms` and `std.web.validation` | Form decoding and validation with errors attached to fields |
| `std.web.templates` and `std.web.static` | HTML rendering and static file serving |
| `std.web.testing` | Sending requests through the same routes and middleware in memory |

A JSON API can skip HTML rendering. A command that fetches a document
can use the HTTP client alone. In both cases the build should reflect
that choice.

### A route table

The application lists its routes in one place. The `Users` and `Mailer`
[traits](EFFECTS.md#traits-for-application-dependencies) are already
in scope. Passing `health` to `get` gives the router a function to call
when a request arrives.
Calling `health(request)` would produce a response immediately.

```prat
from std.http import Request, Response
from std.web import get, post, serve, Stopped, ServeError
from std.web.json import json

fn health(request: Request) -> Response {
    return json(200, {"status": "ok"})
}

fn start(users: Users, mailer: Mailer) -> Stopped | ServeError {
    const register = registration_handler(users, mailer)
    return run serve([get("/health", health), post("/users", register)])
}
```

**Proposed handler construction.** The application supplies
`registration_handler`. It builds a function that keeps the chosen
store and mailer and accepts one `Request`. On each call it validates
the address. An invalid address gets a `400` response before any write.
For a valid address it passes the result of the application's registration
function to `registration_response` below. The router only needs
the resulting function. The syntax for defining a function that keeps
these arguments is still open.

**Proposed server lifetime.** `serve` builds a computation. `run` starts
listening and waits for shutdown or a server error. The server owns
its requests and each request owns its child tasks. A disconnect signals
[cancellation](CONCURRENCY.md#cancelling-a-request). Shutdown stops new
requests and waits for existing work to finish cleaning up before `start`
returns. The caller can then close the pool.

### Returning a response

The [registration function](EFFECTS.md#explicit-returns-and-local-handling)
already knows whether the account exists. The application decides what
to tell the client. Here is one proposed mapping, with application types
and their variants in scope.

```prat
fn registration_response(result: Registration | CreateError) -> Response {
    match result {
        Registered(user) {
            return json(201, {"account": "created", "welcome": "accepted"})
        }
        WelcomePending(user) {
            return json(201, {"account": "created", "welcome": "pending"})
        }
        EmailTaken {
            return json(409, {"error": "email_taken"})
        }
        StoreOffline {
            return json(503, {"error": "store_offline"})
        }
        WriteUnconfirmed {
            return json(500, {"error": "check_account_before_retry"})
        }
    }
}
```

Both successful writes return `201`. If the mailer fails, the client can
see that the account exists. If the store loses contact during the write,
the handler reports the uncertainty. The framework never retries the
registration on the application's behalf.

A useful integration test sends a valid request through the route table
with an in-memory store and a refusing mailer. Check for `201`, a pending
welcome and exactly one stored account. The test needs no listening
socket. A second test sends an invalid address and checks that neither
the store nor the mailer was called.

## What the compiler can ignore

Start at the selected program or test entry point and follow imports,
including imports made by dependencies. A module outside that graph
costs **no source reads, parsing, type checking, code generation or
linking** for this build. Changing it cannot invalidate the build.

Keep the prelude independent of optional modules. The web framework can
use HTTP and JSON. Neither should import the framework, even indirectly.
Keep optional features in separate modules so a basic route can use
the router without pulling in a template engine.

Inside an imported module, the compiler may need to check declarations
that the program never calls. Generate native code and include runtime
support only for reachable operations. An import alone starts no tasks,
opens no sockets and runs no registration hooks.

### Checks for a future toolchain

- Build the greeting from a cold cache with the web sources removed.
  It should still work. Importing a missing web module should give a
  diagnostic at the import.
- Edit the router and rebuild the CPU monitor. The cached monitor
  should still be valid.
- Trace a synchronous JSON filter's imports and inspect its linked code.
  It should need neither HTTP nor a task scheduler.
- Build the two routes above without the template engine or the test
  client. Both endpoints should still work.
- Build a program whose dependency imports the framework. The build
  should include the required web modules and explain the import chain.
