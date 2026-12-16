# Modules, imports, packages and visibility

A Gobby request checks whether an account is allowed to log in. We want
to use the same rule in the server and in a test that has no database.
The [reader trait](SERVICES.md) gives us a natural place to split the code.

## Finding a module

One `.prat` file is one module. Its name starts with the package
name and follows the path beneath `src`. A directory
groups modules. There is no module declaration to keep in sync with the
filename.

```text
accounts/
    prat.toml
    src/
        users.prat
        auth/
            login.prat
gobby/
    prat.toml
    src/
        main.prat
        login_test.prat
        readers/
            postgres.prat
            memory.prat
```

| Module | Responsibility |
| --- | --- |
| `accounts.users` | Defines the user types, lookup error and reader contract. |
| `accounts.auth.login` | Decides whether a user can log in. |
| `gobby.readers.postgres` | Implements the contract using PostgreSQL. |
| `gobby.readers.memory` | Implements it using a map. |
| `gobby.main` | Chooses the reader to pass to the login check. |
| `gobby.login_test` | Tests the login rule with a map. |

The dependency goes from `gobby` to `accounts`. The accounts package can
be checked and tested without the server or its database driver.

## Visibility

| Declaration | Same file | Other files in this package | Another package |
| --- | --- | --- | --- |
| `fn can_login` | Yes | No | No |
| `internal fn memory_users` | Yes | Yes | No |
| `pub effect fn check_access` | Yes | Yes | Yes |

Visibility grants permission to import a name. Each file still imports
the names it uses. For a deferred function, put the visibility modifier
before `effect fn`.

## Exporting the contract

In `accounts/src/users.prat`, the declarations needed by an application
and its storage adapters are public.

```prat
pub struct UserId(Int)

pub enum Status {
    Active
    Suspended
    Deleted
}

pub struct User {
    pub id: UserId
    pub name: String
    pub status: Status
}

pub error StoreError {
    UnknownUser(UserId)
    Unavailable
}

pub trait UserReader {
    fn load(id: UserId) -> User | StoreError
}
```

The proposed member rules keep these declarations predictable.

- Named fields are private unless marked. A struct literal requires
  access to every field it initialises.
- A public single-field wrapper like `UserId(Int)` exposes its constructor.
  Use a private named field when construction must go through validation.
- A public enum or error exposes its variants, so callers can check
  every case. A public trait exposes its required methods.
- Every type in a signature must be visible to everyone who can call
  it. Making `StoreError` private would break `UserReader.load`.
  The compiler should point to both declarations.

## Importing the contract

In `accounts/src/auth/login.prat`, the login check uses a regular named
import. Its helper stays private to the file.

```prat
from accounts.users import StoreError, User, UserId, UserReader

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

pub effect fn check_access(id: UserId, reader: UserReader) -> Bool | StoreError {
    const user = reader.load(id)
    if user is StoreError {
        return user
    }
    return can_login(user)
}
```

Here the compiler can resolve the patterns from the type of `user.status`.
This is a proposal for matching variants across module boundaries. The
function is still deferred. Its visibility changes who can name it.
Only `run` starts a lookup.

In `gobby/src/main.prat`, a request handler can use the public check
with any reader the application passes in.

```prat
from accounts.auth.login import check_access
from accounts.users import StoreError, UserId, UserReader

fn check_request(id: UserId, reader: UserReader) -> Bool | StoreError {
    return run check_access(id, reader)
}
```

The handler has no PostgreSQL import. Application startup chooses the
[production reader](SERVICES.md#postgresql), while a test can supply
`MemoryUsers`. Trying to import `can_login` from `accounts.auth.login`
would fail because that helper is private.

**Proposed import rules.** Bind only the listed names, in this file.
Imports do not re-export names. Two imports introducing the same name
require an explicit alias.

```prat
from accounts.auth.login import check_access as check_account
```

To follow a name, look at its declaration or import. There are no
wildcard imports or implicit searches through sibling directories.

## Sharing a helper inside one package

In `gobby/src/readers/memory.prat`, make the [map implementation](SERVICES.md)
available to other files in `gobby`. Keep the map field private and let
the module build the reader.

```prat
from accounts.users import StoreError, User, UserId, UserReader

internal struct MemoryUsers {
    rows: Map[UserId, User]
}

internal fn memory_users(rows: Map[UserId, User]) -> MemoryUsers {
    return MemoryUsers { rows: rows }
}

impl UserReader for MemoryUsers {
    fn load(self, id: UserId) -> User | StoreError {
        match self.rows.get(id) {
            Some(user) {
                return user
            }
            None {
                return StoreError.UnknownUser(id)
            }
        }
    }
}
```

A test in `gobby/src/login_test.prat` can import the factory. The proposed
qualified spelling `Status.Suspended` names a variant of an imported enum.

```prat
from accounts.auth.login import check_access
from accounts.users import Status, User, UserId
from gobby.readers.memory import memory_users

test "a suspended account is denied" {
    const id = UserId(42)
    const user = User { id: id, name: "Sam", status: Status.Suspended }
    const reader = memory_users({id: user})
    const allowed = run check_access(id, reader)
    assert_equal(allowed, false)
}
```

The test can use the returned reader but cannot reach into `reader.rows`.
An outside package cannot import the factory or its result type.

## What a package supplies

A package is a unit of dependency resolution and
versioning. Its `prat.toml` gives the compiler the package name and the
direct dependencies available to imports. For a standalone script with
no external dependencies, the compiler can treat the file as its own
entry point without a manifest.

The library in `accounts/prat.toml` has no external dependencies.

```toml
[package]
name = "accounts"
version = "0.1.0"
```

In `gobby/prat.toml`, a local path lets us develop the two packages
together. The path is relative to the manifest. This extract shows
only the dependency needed for the login check.

```toml
[package]
name = "gobby"
version = "0.1.0"

[dependencies]
accounts = { path = "../accounts" }
```

An import can start with the current package, the reserved standard
library root `std`, or a direct dependency. Pulling in a library that
happens to depend on another package does not make that package available
for import. Add a direct dependency to use it.

For `from std.json import JsonNull`, resolve `std` against the
[standard library](STDLIB.md) supplied by the selected toolchain.
Only follow imports needed by the current build.

A package can contain many modules. Importing another file in the same
package needs no manifest entry. The proposed executable entry point
is `src/main.prat`. Library modules declare types, functions and constants.
Importing one cannot start the server or open a database connection.

### Resolving an import

For `from accounts.auth.login import check_access` in Gobby, the
compiler can perform three checks in order.

1. Find `accounts` in Gobby's direct dependencies and resolve
   `../accounts` relative to `gobby/prat.toml`.
2. Look for `src/auth/login.prat` in that package.
3. Find a public declaration named `check_access` in the module.

Each failure has a different fix. A missing package points to the
manifest, a missing module points to the path, and a private declaration
points to its visibility. An import never grants access to the internals
of a dependency, even if both packages live in the same repository.

**Proposed cycle rule.** Reject cycles between packages. If the accounts
package imports Gobby's PostgreSQL implementation, show the chain
`gobby → accounts → gobby`. The reader trait already gives the application
a way to pass its implementation into the library.

The [package manager](PACKAGES.md) resolves registry, Git and local
dependencies. Imports use the local key in `prat.toml`. For example,
Gobby can use `postgres` to import the registry package `initium/postgres`.
The proposed root module for `from postgres import Pool` is
`src/lib.prat` inside that dependency. Submodules still follow their paths.

## Implementing a trait from another package

**Proposed rule.** An [explicit implementation](GENERICS.md#a-trait-describes-behaviour)
must live in the package that declares the trait or the outer type.
Reject overlapping implementations. Here `gobby` owns `MemoryUsers`, so
it can implement `accounts.users.UserReader` for that type. A third
package that owns neither can wrap the reader in a local struct.

The implementation travels with the type. The test imports the factory
and can pass the resulting value to `check_access` without importing
a separate implementation.

## Checks for a future compiler

| Change | Expected result |
| --- | --- |
| Move `login.prat` from `auth/` to `access/` | The new import path is `accounts.access.login`. Diagnose stale imports. |
| Import `can_login` from a sibling file | Report that the helper is private to `accounts.auth.login`. |
| Import `memory_users` from a package that depends on `gobby` | Report that the factory is internal to `gobby`. |
| Change `MemoryUsers` to private | Reject the internal factory signature because its result type is private. |
| Import `UserId` from `accounts.auth.login` | Suggest the defining module, `accounts.users`. |
| Remove the accounts dependency from Gobby | Reject the import before running any code. |
