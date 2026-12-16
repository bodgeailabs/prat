# Typed errors and effects

## When does the work happen?

`fn` runs immediately when called. `effect fn` builds a computation
whose body runs when requested with `run`. The compiler tracks external
interactions in both kinds of function. Application code chooses and
passes dependencies using ordinary values.

For example, [a simple greeting](SYNTAX.md#immediate-and-deferred-calls)
can use `print` in an ordinary function. The compiler tracks the write to
standard output even when a script calls `greet("Sam")` directly.

## Running a lookup

```prat
effect fn fetch_user(id: UserId, users: UserReader) -> User | StoreError {
    return users.load(id)
}

effect fn login_allowed(id: UserId, users: UserReader) -> Bool | StoreError {
    const user = run fetch_user(id, users)
    if user is StoreError {
        return user
    }
    return can_login(user)
}
```

The return type after `->` describes the outcome of **running** the
computation. Both functions take a [reader](SERVICES.md) as an argument.
The [login rule](SYNTAX.md#exhaustive-pattern-matching) only checks the
status of a user we already have.

```prat
const check = login_allowed(id, reader)
const decision = run check
```

The first line selects the reader and builds a computation without
querying the store. The computation [keeps its inputs](OWNERSHIP.md#deferred-work-keeps-its-inputs).
The second line runs the lookup once. A suspended
account produces `false`. An unavailable store produces an error, which
reaches the caller because `login_allowed` explicitly returns it.

An ordinary function can also use `run`. Its effects include those of
the computation it runs. The compiler should distinguish effects of
evaluating arguments now from effects of running a deferred body later.

For independent operations, [`together`](CONCURRENCY.md#one-computation-for-two-reads)
builds a single computation that waits for both results. An error from one
operation leaves the other running. The caller receives both values and
decides which errors to return.

## Returning errors

Prat returns expected errors as values. **Only `return` passes a result
back to the caller.** Binding the result of an ordinary call or a
`run` keeps every alternative in its type. The next line runs even if
the result is an error.

The [rules for unions and type narrowing](SYNTAX.md#unions-and-type-narrowing)
apply to errors just as they do to other values. The `error`
declaration remains a proposal.

## Passing a value or an operation

A deadline is data. If the caller has already taken a reading, pass the
reading in too. The same inputs always produce the same answer.

```prat
fn expired_at(deadline: Instant, now: Instant) -> Bool {
    return now >= deadline
}
```

When the function needs a fresh reading, pass a clock.

```prat
trait Clock {
    fn now() -> Instant
}

fn expired(deadline: Instant, clock: Clock) -> Bool {
    return expired_at(deadline, clock.now())
}
```

Each call to `expired` takes one reading. A CPU monitor that wants all
rows in a frame to agree can read the clock once and pass the same value
to `expired_at` for every row.

## Declaring error values

**Proposed declaration.** An `error` is an enum that marks a result as
requiring attention. The compiler should flag a discarded result that
could contain an error. The declaration has no effect on control flow.

```prat
error SampleError {
    NoElapsedTime
    CounterReset
}

fn elapsed(before: U64, after: U64) -> U64 | SampleError {
    if after < before {
        return CounterReset
    }
    if after == before {
        return NoElapsedTime
    }
    return after - before
}
```

The CPU monitor can wait for another tick if no time has elapsed. A reset
means it needs a new baseline. Both errors are ordinary return values.
This calculation can return an error without needing any external service.

## Traits for application dependencies

The [trait](GENERICS.md#a-trait-describes-behaviour) `Users` describes
a store that can load and create users.
Each method runs on the instance passed by the caller. For this example,
`Email` is a validated address.

```prat
error StoreError {
    UnknownUser(UserId)
    Unavailable
}

error CreateError {
    EmailTaken
    StoreOffline
    WriteUnconfirmed
}

error MailError {
    DeliveryRefused
    DeliveryUnconfirmed
}

enum Delivery {
    Accepted
}

trait Users {
    fn load(id: UserId) -> User | StoreError
    fn create(email: Email) -> User | CreateError
}

trait Mailer {
    fn welcome(user: User) -> Delivery | MailError
}
```

`Users` could be implemented by a database or a small in-memory table.
The [repository walkthrough](SERVICES.md) shows how an application can
choose between implementations.

## Explicit returns and local handling

In the [registration API](SYNTAX.md#an-api-that-can-partly-succeed), we
pass a creation error back to the caller and handle a mail error locally.

```prat
fn register(email: Email, users: Users, mailer: Mailer) -> Registration | CreateError {
    const user = users.create(email)
    if user is CreateError {
        return user
    }

    match mailer.welcome(user) {
        Accepted {
            return Registered(user)
        }
        DeliveryRefused | DeliveryUnconfirmed {
            return WelcomePending(user)
        }
    }
}
```

The binding starts with type `User | CreateError`. The `is`
test narrows it to `CreateError` inside the block. Since that branch
returns, the only value that can reach the mailer is a `User`. The same
rule works for any union.

`match` handles each delivery outcome. Both mail errors become
`WelcomePending(user)`, so the function takes a `Mailer` but returns no
`MailError`. Storing the delivery result in a local variable before
matching it would have exactly the same behaviour.

The compiler rejects `mailer.welcome(users.create(email))` because the
mailer accepts only a `User`. A function that accepts `User | CreateError`
can take the same argument directly and decide what to do with it.

### What can we safely retry?

| Outcome | What the caller knows |
| --- | --- |
| `EmailTaken` | An account already uses this address. |
| `StoreOffline` | This store guarantees the request never reached the write. |
| `WriteUnconfirmed` | The write may have committed. Check before retrying. |
| `WelcomePending(user)` | The account exists. Check delivery or retry only the email with a stable deduplication key. |
| `Registered(user)` | The account exists and the mail service accepted the message. |

The [web handler](STDLIB.md#returning-a-response) turns these outcomes
into HTTP responses. This keeps the retry decision visible to the client.

## Choosing test doubles

```prat
fn simulate(email: Email) -> Registration | CreateError {
    return register(email, memory_users(), refusing_mailer())
}
```

With a fresh address and a mailer that refuses delivery, a test should
see `WelcomePending(user)` and exactly one saved account. With a store
that returns `WriteUnconfirmed`, the mailer should see no calls.

## Checks at the boundary

The compiler checks argument and return types. It should also show
the external operations reachable through calls. A live mailer may send
a message over the network. An in-memory mailer can record a message
locally. When the implementation is unknown, report possible operations
conservatively. The syntax for public effect constraints is still open.

| Change | Expected diagnostic |
| --- | --- |
| Remove the `if` block from `register` | The mailer expects `User`, but `user` could still be a `CreateError`. |
| Remove `CreateError` from the result of `register` | The explicit `return user` in the error branch no longer fits the declared type. |
| Omit `refusing_mailer()` in `simulate` | The call to `register` is missing its `mailer` argument. |
| Add a new variant to `MailError` | The welcome match is missing a case. |
