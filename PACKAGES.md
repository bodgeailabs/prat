# Package management

Prat's package manager lives in the `prat` executable. A project declares
dependencies in `prat.toml` and commits the resolved graph in `prat.lock`.
Projects share a download cache.

The toolchain supplies the [standard library](STDLIB.md), including
`std.web`. Imports under `std` require no registry lookup or lockfile
entry. A web application can add a database driver independently.

This is a design draft. The commands, packages and registry addresses
below are examples. The exact version rules, file formats and cache
layout are proposals.

## From the registry to an import

Suppose Gobby needs a PostgreSQL driver. From the project directory, run

```sh
prat add initium/postgres
```

The package manager looks up `initium/postgres` in the default registry.
Suppose the newest compatible release is 2.1.0. The proposed default is
to add a compatible version range and lock the exact release.

```toml
[package]
name = "gobby"
version = "0.1.0"
prat = "1.0"

[dependencies]
accounts = { path = "../accounts" }
postgres = { package = "initium/postgres", version = "^2.1.0" }
```

In `src/readers/postgres.prat`, the driver can now be imported alongside
the local [accounts package](MODULES.md#what-a-package-supplies).

```prat
from postgres import Pool as PgPool
from accounts.users import UserReader
```

Three names serve different purposes.

| Name | Where it matters |
| --- | --- |
| `initium/postgres` | Identifies the published package within its registry. |
| `postgres` | The dependency key in Gobby's manifest and the root of its imports. |
| `PgPool` | A local name for the driver's public `Pool` type in this file. |

**Proposed root module.** `from postgres import Pool` looks for a public
`Pool` in the dependency's `src/lib.prat`. A submodule such as
`postgres.query` maps to `src/query.prat`. Reserve `lib.prat` for the
root so there is only one import path for that file. A package that
exports only submodules can omit it. Importing a dependency never
exposes its private or internal declarations.

The driver may depend on a TLS library. To import that library directly,
Gobby must declare it too. The driver resolves its own imports using
its own manifest.

## Where packages come from

A second example shows the supported sources side by side.

```toml
[dependencies]
markdown = "^1.4.0"
postgres = { package = "initium/postgres", version = "^2.1.0" }
accounts = { path = "../accounts" }
analytics = { git = "https://git.example/team/analytics", tag = "v1.0.0" }
billing = { registry = "company", package = "finance/billing", version = "^2.0.0" }

[dev-dependencies]
faker = { package = "testing/faker", version = "^1.0.0" }
```

- **Registry.** Published packages have an owner and a name. One proposed
  shorthand reserves bare names such as `markdown` for `prat/markdown` in the
  default registry. Never guess an owner from a search result.
- **Private registry.** Resolve `company` through configuration in
  `~/.prat/config.toml`. If that registry is unavailable or rejects
  access, report the error. Never retry against a public registry.
- **Git.** Resolve a tag to a commit and record the full commit ID.
  A locked install keeps that commit even if the tag moves.
- **Path.** Resolve the directory relative to the declaring manifest.
  Edits are visible immediately. The lockfile cannot freeze the contents
  of a local directory.
- **Development.** A package's test dependencies are available to its own
  tests. Consumers of the library do not inherit them.

The local key must be a valid import name. Reject duplicate keys or a
collision with the current package or `std`. Two packages with the same
short name can use different keys.

## Choosing a version

The resolver checks the project's Prat version, each release's toolchain
requirements and the constraints from dependencies. In this proposal,
`prat = "1.0"` targets the 1.x toolchain from 1.0 onwards.

| Requirement | Accepted stable versions |
| --- | --- |
| `"2.1.0"` | Exactly 2.1.0 |
| `"^2.1.0"` | At least 2.1.0 and below 3.0.0 |
| `"^0.4.2"` | At least 0.4.2 and below 0.5.0 |
| `"^0.0.3"` | Exactly 0.0.3 |

Prefer compatible locked versions. When selecting a new release, try
the newest compatible stable version first. If the resolver cannot
satisfy the graph, show the dependency paths and conflicting constraints.
Leave the last working manifest and lockfile intact.

## What gets downloaded and locked

1. Read the manifest and any existing lock. Resolve missing versions and
   their transitive dependencies using registry metadata.
2. Fetch missing archives into temporary storage. Verify the expected
   digests before making the contents available to the build. A mismatch
   is an error. Never silently change the expected digest to match.
3. Reuse verified content in the global cache. Installation runs no
   arbitrary package scripts by default.
4. After a successful add or update, save the manifest changes and the
   resolved graph. Commit both files.

Here is an illustrative extract from `prat.lock` after an update to 2.1.4.
The digest strings are placeholders. Real entries need full digests.

```toml
format = 1

[[package]]
name = "initium/postgres"
version = "2.1.4"
source = "registry+https://registry.prat.example"
checksum = "sha256:<postgres-archive-digest>"
dependencies = ["prat/tls@1.3.2"]

[[package]]
name = "prat/tls"
version = "1.3.2"
source = "registry+https://registry.prat.example"
checksum = "sha256:<tls-archive-digest>"
dependencies = []
```

The example uses one registry. A complete lock must distinguish sources
even when the names and versions match. Persist the resolved registry
identity so a change to local registry configuration cannot silently
redirect a locked package. Keep credentials out of both project files.

### A clean checkout

```sh
prat install --locked
prat build
```

A locked install may download missing content. It must use the recorded
sources, versions and checksums. If the lock is missing or incompatible
with the manifest, fail without rewriting it. A new upstream release on
its own never makes the lock stale.

For example, with 2.1.4 locked, both a developer and CI keep 2.1.4 after
2.2.0 ships. Running `prat update postgres` can select 2.2.0 if the graph
allows it. The range still excludes 3.0.0.

### Shared cache

```text
~/.prat/
    bin/
    cache/
        registry/
        packages/
        builds/
    config.toml
```

Store downloaded package contents by digest. Projects using identical
content can reuse it. Compiled artefacts also depend on compiler version,
target, build options and the resolved inputs. Reuse a build only when
those match. Deleting the cache should leave the project's dependency
choices intact.

## Commands

| Command | Behaviour |
| --- | --- |
| `prat add initium/postgres` | Resolve a compatible release and add it under the local name `postgres`. |
| `prat add initium/postgres@2.1.0` | Request an exact release. |
| `prat add --dev testing/faker` | Add a development dependency. |
| `prat remove postgres` | Remove the direct dependency and prune unreachable entries from the lock. |
| `prat install` | Fetch missing content, resolving changes if needed. |
| `prat install --locked` | Install the recorded graph without changing the lock. |
| `prat run`, `prat build` | Ensure dependencies are installed before running or building. |
| `prat update` | Refresh the graph within the manifest's constraints. |
| `prat outdated` | Show installed, compatible and latest versions. |
| `prat tree` | Explain which package pulled in each dependency. |
| `prat search postgres` | Search registry metadata and show qualified package names. |
| `prat publish` | Publish a version under an authorised namespace. |

## What changes when a dependency updates?

The registry should show source, generated API documentation, release
history, dependency graphs, toolchain compatibility and download statistics.

Prat can also use [compiler-tracked effects](EFFECTS.md#checks-at-the-boundary)
to explain a change. Suppose a new driver release starts reading
environment variables. A useful update report would identify the package,
the new operation and the call that introduced it. Distinguish operations
available anywhere in a package from those reachable in this build.
Flag foreign code and unknown behaviour explicitly.

A future `[permissions]` section could restrict network, filesystem,
environment and process access. Enforcement, including how to handle
foreign code, is still open. A capability report alone cannot enforce
isolation.
