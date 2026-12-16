# Passing dependencies in application code

Prat leaves dependency injection to application authors. A program can
pass a dependency as an argument, group related values in a struct or
use a library. The language has no built-in container or service lookup.

Here a login check takes a reader as an ordinary argument. The server
passes a PostgreSQL reader. Tests pass a reader backed by a map. Both
use the same [login rule](SYNTAX.md#exhaustive-pattern-matching) and
[store errors](EFFECTS.md#traits-for-application-dependencies).
The [module walkthrough](MODULES.md#sharing-a-helper-inside-one-package)
places these definitions in separate files and uses an internal factory
to keep the map private.

## 1. Describe the operations

A [trait](GENERICS.md#a-trait-describes-behaviour) tells the compiler
which operations a value must support. Each implementation declares
its conformance with `impl`. The application chooses an instance and
passes it to the function.

```prat
trait UserReader {
    fn load(id: UserId) -> User | StoreError
}
```

Every implementation must return a `User`, `UnknownUser(id)` or
`Unavailable`. A function that takes a `UserReader` can call `load`.
Calling `create` would be a type error.

The compiler checks the method signatures of both implementations.
Here `load` is an ordinary `fn`, so it runs as soon as it is called.

## 2. Implement the same lookup twice

Start with the in-memory implementation. Each instance holds its own map.

```prat
struct MemoryUsers {
    rows: Map[UserId, User]
}

impl UserReader for MemoryUsers {
    fn load(self, id: UserId) -> User | StoreError {
        match self.rows.get(id) {
            Some(user) {
                return user
            }
            None {
                return UnknownUser(id)
            }
        }
    }
}
```

In `reader.load(id)`, `self` refers to `reader`. The caller receives an
[independent value](OWNERSHIP.md#passing-and-returning-values). Editing
the returned user leaves the map entry unchanged.

### PostgreSQL

Assume the application already has a connection pool. In this example
`one_or_none[User]` binds the ID to `$1` and decodes at most one row.
Its result type is `Maybe[User] | QueryError`. These are illustrative
driver and type names.

```prat
struct PostgresUsers {
    pool: PgPool
}

impl UserReader for PostgresUsers {
    fn load(self, id: UserId) -> User | StoreError {
        const row = self.pool.one_or_none[User](
            "select id, name, status from users where id = $1",
            id
        )

        if row is QueryError {
            return Unavailable
        }

        match row {
            Some(user) {
                return user
            }
            None {
                return UnknownUser(id)
            }
        }
    }
}
```

Only a successful query with no matching row produces `UnknownUser`.
The caller can distinguish that outcome from an outage without importing
a PostgreSQL error type.

## 3. Pass the reader as an argument

```prat
effect fn check_access(id: UserId, reader: UserReader) -> Bool | StoreError {
    const user = reader.load(id)
    if user is StoreError {
        return user
    }
    return can_login(user)
}
```

The compiler checks the type of the reader at the call site. The
ordinary `can_login` function takes just a `User`. It knows nothing
about storage.

## 4. Choose an implementation

At startup the server puts its [pool handle](RESOURCES.md#one-pool-for-the-server)
into a reader and passes that reader to the request handler. The server
closes the pool after the last request finishes.

```prat
const reader = PostgresUsers { pool: pool }

fn check_request(id: UserId, reader: PostgresUsers) -> Bool | StoreError {
    const check = check_access(id, reader)
    return run check
}
```

The application chooses the reader when it builds `check`. Running the
computation later uses that same reader. The query happens when the body
runs. The [database contents](OWNERSHIP.md#resources-and-external-state)
can change between those two steps.

### A test with no database

```prat
test "suspended accounts cannot log in" {
    const id = UserId(42)
    const user = User { id: id, name: "Sam", status: Suspended }
    const reader = MemoryUsers { rows: {id: user} }
    const decision = run check_access(id, reader)
    assert_equal(decision, false)
}
```

The test block and assertions are illustrative. The important part is
that the test invokes the same `check_access` as the server.
The [counting reader](GENERICS.md#composition-by-delegation) shows how
to observe these calls by wrapping either implementation.

| Reader behaviour | Expected result |
| --- | --- |
| Finds an active user | `true` |
| Finds a suspended or deleted user | `false` |
| Has no matching row | `UnknownUser(id)` |
| Cannot query the database | `Unavailable` |

## What the compiler checks

- Calling `check_access(id)` omits a required argument.
- A reader whose `load` method returns a driver error outside
  `User | StoreError` violates the contract.
- Effect tracking still applies. A reviewer should be able to trace the
  query through the PostgreSQL implementation. When the implementation
  is unknown, the compiler should distinguish possible effects from
  operations it can prove will happen.
