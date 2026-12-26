---
status: accepted
date: 2026-11-15
supersedes: []
superseded_by:
governs:
  - specs/distribution.md#building-the-daemon
  - specs/architecture.md#files
---

# 0002: Build the daemon with a pure-Go SQLite driver and CGO disabled

This record was written after the fact, on 2026-12-25, from the sources cited here: the research
notes [`docs/research/distribution.md`](../../docs/research/distribution.md) ("CGO and the SQLite
driver") and [`docs/research/open-questions.md`](../../docs/research/open-questions.md) (Q2), and
pull request #4, which merged the bootstrap specs. Decided by the project owner.

## Question

Which SQLite driver opens the daemon's two databases, and does the build need CGO?

## Constraints

- The WhatsApp library imports no driver of its own, accepts any driver whose name parses as
  SQLite, and refuses to set up its tables unless foreign keys are on.
- The daemon ships as prebuilt binaries for linux and darwin on x64 and arm64.

## Options

### A: `mattn/go-sqlite3` (CGO)
- **Buys:** The smallest binary measured (8.4 MB on linux/amd64), the driver the library's own doc
  comments use.
- **Costs:** Needs CGO and a C toolchain per target; a build with CGO disabled compiles but fails
  at runtime; cross-compiling from Linux to darwin failed without a macOS C toolchain; the binary
  links glibc dynamically, which brings a musl question.

### B: `modernc.org/sqlite` (pure Go)
- **Buys:** Works with CGO disabled; the library's upgrade and foreign-key check passed; one Linux
  host cross-compiled all four targets with plain `GOOS`/`GOARCH`; static binaries.
- **Costs:** About 2.5 MB larger (11.0 MB); slow first builds; behaviour under real message load
  with the library untested at the time.

### C: `ncruces/go-sqlite3` (pure Go, SQLite translated from Wasm)
- **Buys:** Works with CGO disabled; the library's upgrade and foreign-key check passed.
- **Costs:** The largest binary measured (12.1 MB); cross-compiling and the exact target list not
  tested.

## Choice

A pure-Go driver with CGO disabled (B or C over A). The research's reason: pure Go makes each
per-platform binary a plain cross-compile, where CGO needs a C toolchain per target or native
runners per platform.

- A lost for that reason.
- Between B and C, the reason for the pick is not recorded; the spec requires only a pure-Go
  driver.

Consequences: the connection string, with foreign keys, WAL and a busy timeout, is fixed in one
place and covered by a test, because the library refuses to run without the foreign-key pragma.

## Revisit if

- A pure-Go driver shows real problems under message load (`SQLITE_BUSY`, WAL behaviour), which
  the research named as unknown.
- Binary size or build time becomes a constraint that outweighs single-runner cross-compiling.
