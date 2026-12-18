# Prat syntax

This is a working draft. We use the three programs from the
[design philosophy](PHILOSOPHY.md) to see how each choice reads in context.
The examples use four spaces, `snake_case` for names and `PascalCase` for
types. The formatting and naming conventions are provisional.

## Modules and visibility

Each file defines a module. In a package called `accounts`, the path
`src/auth/login.prat` gives the module its name, `accounts.auth.login`.
Use `from accounts.auth.login import check_access` to bring a public
function into scope.

Declarations are private to the file by default. Use `internal` for
access across the package and `pub` for access from other packages.
The [module walkthrough](MODULES.md) follows one call across both
boundaries. Examples shown in isolation may omit imports and visibility
modifiers. The [prelude](STDLIB.md#the-prelude) lists the names every
file starts with.

## Functions, blocks and returns

Use `fn` to declare a function. Write each parameter's name followed by
`:` and its type, even when it has a default. The receiver `self` in an
[implementation](GENERICS.md#a-trait-describes-behaviour) gets its type
from the `impl` header. For a function that returns a value, write the
result type after `->`.

Braces delimit blocks. Indentation helps the reader see the structure.
Moving a line left or right without moving a brace leaves the program's
meaning unchanged.

Every path that produces a result uses an explicit `return`, including
paths that [return an error](EFFECTS.md#explicit-returns-and-local-handling).
A final expression on its own never becomes the result. Calling a
function cannot silently return from its caller.

For example, the CPU monitor takes a load expressed as a fraction.

```prat
fn status(load: Float, limit: Float = 0.9) -> String {
    if load >= limit {
        return "busy"
    }
    return "normal"
}
```

By default, the function returns early at 90% load or above. Replacing
the last line with just `"normal"` would leave the other path without
a return value.

## Named arguments and defaults

Write `limit: Float = 0.9` in the declaration. A caller can leave out
the limit, name it with `limit=0.80` or pass it by position.

```prat
assert_equal(status(0.85), "normal")
assert_equal(status(0.85, limit=0.80), "busy")
assert_equal(status(0.85, 0.80), "busy")
assert_equal(status(limit=0.80, load=0.85), "busy")
```

The named form is useful here because both numbers are fractions.
It also explains the `4` in [`parallel_map(batches, summarise, workers=4)`](CONCURRENCY.md#using-more-than-one-core).

Put required parameters first. At a call, supply positional arguments
first, then name any remaining arguments in any order. Each parameter
can receive one value. A default fills an omitted argument. A parameter
of type `Maybe[User]` still requires an argument unless it declares a
default such as `= None`.

| Call | What the compiler should explain |
| --- | --- |
| `status(limit=0.80)` | The required argument `load` is missing. |
| `status(0.85, load=0.80)` | The first argument already supplied `load`. |
| `status(load=0.85, 0.80)` | A positional argument follows a named one. Write `limit=0.80`. |
| `status(0.85, limt=0.80)` | Unknown argument `limt`. Suggest `limit`. |

Callers can rely on the parameter names of a public function. Renaming
`limit` would break callers that use `limit=`. See the proposed rule
for [calls through function values](FUNCTIONS.md#names-and-defaults-on-function-values).

### Constant defaults

Defaults must be values the compiler can determine at compile time,
such as `0.9`, `None` or `[]`. Check the default against the parameter
type at the declaration. A `const` binding can hold a value obtained
at runtime, so the keyword alone doesn't qualify it as a default.
Reject defaults that call `clock.now()` or depend on another parameter.

Each call gets an independent [value](OWNERSHIP.md). In this example
the type of `[]` comes from `List[Float]`.

```prat
fn record(load: Float, history: List[Float] = []) -> List[Float] {
    let updated = history
    updated.append(load)
    return updated
}

const first = record(0.42)
const second = record(0.85)
const both = record(0.85, history=first)
```

`first` holds `[0.42]`, `second` holds `[0.85]` and `both` holds
`[0.42, 0.85]`. An omitted history never accumulates earlier samples.

**Proposed evaluation order.** Evaluate supplied arguments once in
the order written, even when names change their positions. Fill any
omitted defaults before entering a `fn` or building the computation
for an `effect fn`. Only `run` executes the deferred body.

## Immediate and deferred calls

Calling a `fn` runs its body immediately. Ordinary functions can interact
with the outside world. The compiler tracks those interactions.

```prat
fn greet(name: String) {
    print("Hello, {name}")
}

greet("Sam")
```

This prints `Hello, Sam` at the call site. A function with no result can
finish at the closing brace.

Calling an `effect fn` creates a computation. Use `run` to execute it.

```prat
effect fn greet_later(name: String) {
    greet(name)
}

const greeting = greet_later("Sam")
run greeting
```

Only the last line prints. The caller passes arguments when it builds
the computation. `run` executes the body with those arguments.
You can also write `run greet_later("Sam")`
to create and execute the computation in one step. See
[running a lookup](EFFECTS.md#running-a-lookup) for a computation that
returns a value or an error.

Use `together` to combine independent computations. Both start when the
combined computation runs. Each result keeps its own errors.

```prat
const (threads, unread) = run together(inbox, count)
```

The first name receives the result of `inbox`, even if `count` finishes
first. See the [inbox example](CONCURRENCY.md#one-computation-for-two-reads)
for how to handle a partial result.

## Functions as values

Write `type Handler = fn(Request) -> Response` for a function that
accepts one request and returns a response. Pass `health` to give the
router the function. Write `health(request)` to call it.

A function can define a named function inside its body or use an
anonymous function such as `fn(load: Float) -> Bool { return load >= 0.9 }`.
Both forms keep the parameter types, result type and explicit returns,
even when the caller already specifies the [callback type](FUNCTIONS.md#a-short-callback).
Use `effect fn` in the function type when a call builds a computation.

An inner function can read and update a surrounding `let`. Each read
sees its current value. A captured `const` stays read-only. See the
[CPU monitor](FUNCTIONS.md#a-cpu-monitor-reloads-its-settings) for a
threshold that changes between calls.

## Deferred cleanup

Write `defer file.close()` after opening a file successfully. Execution
continues with the next statement. The [cleanup rules](RESOURCES.md#closing-a-file)
propose running the close when the enclosing block exits, including on
an early return or cancellation. There is no separate `run` for cleanup.

## Statements and control flow

Newlines end statements. There are no semicolons. Control-flow statements
use braced blocks, including each arm of a `match`.
Write conditions and loop headers directly after the keyword, as in
`if ready {` and `for item in items {`. Parentheses can still group
parts of a condition.

Combine conditions with `and`, `or` and `not`. To choose between two
values, write `return "busy" if load >= limit else "normal"`.
The [conditional expression](EXPRESSIONS.md#choosing-a-value) evaluates
only the selected branch. The surrounding `return` remains explicit.

**Proposed wrapping rule.** Inside a pair of parentheses, a newline can
split an expression across lines. Keep the start of a returned value on
the same line as `return`. That way, the reader can see immediately
whether a function is returning a value.

```prat
return registration_result(
    user,
    welcome_sent
)
```

## Local bindings

Use `const` for read-only access. A `const` can take its value at runtime.
Use `let` to reassign a name or edit its value. Assigning a list to
another name gives it [independent value semantics](OWNERSHIP.md).

```prat
const original = [1, 2, 3]
let extended = original
extended.append(4)
```

`original` still contains three numbers. This holds for nested data too.
A [resource handle](RESOURCES.md) keeps its identity when assigned.
For example, a `const` file handle can read from its file and advance
the cursor, even though the binding itself cannot change.

A streaming JSON filter can count errors without keeping every record.
Only the running total needs to change.

```prat
fn count_errors(records: Records) -> Int {
    let count = 0
    for record in records {
        const level = record.level
        if level == "error" {
            count += 1
        }
    }
    return count
}
```

The compiler infers both local types. Each iteration introduces a fresh
`level`. Assigning to it again would be an error. The update to `count`
is legal because its declaration allows reassignment. The
[increment](EXPRESSIONS.md#counting-records) keeps `count` an `Int`.
It adds no error case to the result of `count_errors`.

## Everyday types

| Type | Meaning | Example |
| --- | --- | --- |
| `Bool` | A truth value | `true`, `false` |
| `Int` | A whole number | `42`, `-7` |
| `Float` | A floating-point number | `0.85` |
| `String` | Unicode text | `"café"` |
| `Bytes` | A sequence of raw bytes | Data read from a pipe |

**Proposed numeric defaults.** Use a signed 64-bit `Int` and a 64-bit
`Float` on every target. An unannotated whole number defaults to `Int`
and a fractional literal defaults to `Float`. Where the surrounding type
is known, check that the literal fits it. A CPU counter can use the full
range of `U64`, even when the current reading is small.

```prat
const retries = 3
const threshold = 0.9
const ticks: U64 = 120
```

Use `I8`, `I16`, `I32`, `I64` for signed integers, `U8`, `U16`, `U32`,
`U64` for unsigned integers and `F32`, `F64` for floating point when
layout matters. In this proposal, `Int` and `Float` are aliases for `I64`
and `F64`. A literal such as `256` cannot initialise a `U8`.

With integer operands, `3 / 4` gives `0`. Use `Float(3) / Float(4)`
for `0.75`. The [arithmetic walkthrough](EXPRESSIONS.md#arithmetic)
also considers overflow and division by zero.

A JSON filter reads `Bytes` from a pipe. Decoding those bytes as UTF-8
can fail. Once decoding succeeds, the rest of the program can work with
`String` without repeating that check.

## Collections

Square brackets after a type name give its arguments. A `List` can grow,
an `Array` has a fixed length, a `Map` associates keys with values and a
`Set` keeps just one copy of each distinct value.

```prat
const history: List[Float] = [0.42, 0.65]
const sample: Array[U64, 2] = [120, 300]
const labels: Map[Int, String] = {0: "main", 1: "worker"}
const watched: Set[Int] = Set([0, 1])
```

**Proposed literals.** A bare `[120, 300]` infers a `List[Int]`. With the
array annotation above, the compiler checks both the element type and
the number of elements. The length belongs to the type, so a function
expecting two counters can't accidentally receive three.

Reserve `{key: value}` for maps and use `Set(...)` to build a set from a
sequence. Empty collections need enough context to infer their types.

```prat
const names: List[String] = []
const counts: Map[String, Int] = {}
```

## Structures, enums and aliases

Use `struct` for named fields that belong together and `enum` for a choice
between alternatives. A user has an ID, a name and a status. The status
has exactly one of three possible values.

```prat
struct User {
    id: UserId
    name: String
    status: Status
}

enum Status {
    Active
    Suspended
    Deleted
}
```

Use `type` to give an existing type another name.

```prat
type Headers = Map[String, String]
```

`Headers` and `Map[String, String]` are interchangeable. If we want the
compiler to reject an order ID where a user ID is expected, giving
`Int` two aliases won't do it.

## Generic functions and types

Use the same square brackets as `List[String]` to name a type parameter.
In `fn first[T](items: List[T]) -> Maybe[T]`, the two uses of `T`
connect the element type to the return type. The caller can write
`first(names)` when the compiler knows the element type. See
[generics, traits and composition](GENERICS.md) for examples.

Use `trait` to declare shared behaviour and `impl Ranked for Job` to
supply the methods for a particular type. An implementation must be
explicit even when a type already has methods with the right names.

## Distinct domain types

**Proposed syntax.** Use a single-field `struct` with an unnamed field
when all the meaning is in the type's name. The declaration mirrors the
constructor and uses a keyword we already know.

```prat
struct UserId(Int)
struct OrderId(Int)

const customer = UserId(42)
const purchase = OrderId(42)
```

A function expecting a `UserId` accepts `customer`. Passing `purchase`
or a bare `42` is a type error. Once the IDs have names, the compiler
can catch a mix-up even if the numbers happen to be identical.

Wrapping an integer doesn't prove that a user exists. Likewise, wrapping
a string alone can't establish that it's a valid email address. Under
the [proposed field rules](MODULES.md#exporting-the-contract), a public
`Email` struct can keep its raw address private and expose a public
function that validates the input before constructing the value.

## Unions and type narrowing

Use `|` to describe a value that can have one of several types. Use `is`
to check which type you have.

```prat
fn label(value: User | String) -> String {
    if value is User {
        return value.name
    }
    return value
}
```

Inside the block, the compiler knows `value` is a `User`. Because that
branch returns, only a `String` can reach the last line. This is type
narrowing. The same rule lets a caller [return an error explicitly](EFFECTS.md#explicit-returns-and-local-handling)
and continue with the successful value.

## Exhaustive pattern matching

Each arm of a `match` starts with a pattern followed by a block. Use `|`
to share a block between alternatives.

```prat
fn can_login(user: User) -> Bool {
    match user.status {
        Active {
            return true
        }
        Suspended | Deleted {
            return false
        }
    }
}
```

The compiler checks that the patterns cover every possible value. If we
add `PendingVerification` to `Status`, this function needs a decision about
whether those users can log in.

The wildcard `_` covers all remaining values, including future variants.
Use it when the same behaviour makes sense for any other value. Here we
list the variants so that a new status prompts a review of the login rule.

## Optional values

A `User` always denotes a user. Use `Maybe[User]` when a lookup can
legitimately come up empty. We can describe `Maybe` with the same enum
syntax as any other choice.

```prat
enum Maybe[T] {
    Some(T)
    None
}
```

Here `T` stands for the type of the value, if present. In a user lookup,
`Some(user)` carries a `User` and `None` means there was no matching ID.
Ordinary exhaustive matching handles both.

```prat
fn find_user(users: Map[UserId, User], id: UserId) -> Maybe[User] {
    return users.get(id)
}

fn display_name(user: Maybe[User]) -> String {
    match user {
        Some(found) {
            return found.name
        }
        None {
            return "Guest"
        }
    }
}
```

Editing a user returned by the lookup leaves the map unchanged.
Only the display code decides to call
a missing user a guest. If a database is unreachable, returning `None`
would hide a failure. The caller needs a separate way to handle it.

**Proposed lookup rule.** Use `.get(key)` on a map and `.get(index)` on
a list or array. A missing key or an out-of-bounds index gives `None`.
A JSON filter can then tell a missing field (`None`) from a field whose
value is JSON null (`Some(JsonNull)`).

## An API that can partly succeed

A successful database write followed by a failed email still leaves us
with an account. An enum variant can carry data, so we can keep the saved
user in either outcome.

```prat
enum Registration {
    Registered(User)
    WelcomePending(User)
}

fn registration_result(user: User, welcome_sent: Bool) -> Registration {
    if welcome_sent {
        return Registered(user)
    }
    return WelcomePending(user)
}
```

Matching a variant gives its payload a name inside that arm. The caller
can check the email delivery without creating a second account.

```prat
match result {
    Registered(user) {
        show_profile(user)
    }
    WelcomePending(user) {
        check_delivery(user)
    }
}
```

A failed write can leave the caller unsure whether the account exists.
The [typed errors and effects draft](EFFECTS.md) shows how to express
that uncertainty and how to supply the store and mailer.
