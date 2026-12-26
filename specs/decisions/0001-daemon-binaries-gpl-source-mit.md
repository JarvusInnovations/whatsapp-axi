---
status: accepted
date: 2026-11-15
supersedes: []
superseded_by:
governs:
  - specs/distribution.md#licence
  - specs/architecture.md#licence
---

# 0001: Ship daemon binaries under GPL-3.0 and keep the source MIT

This record was written after the fact, on 2026-12-25, from the sources cited here: the research
note [`docs/research/open-questions.md`](../../docs/research/open-questions.md) (Q1) and
[`docs/research/whatsmeow.md`](../../docs/research/whatsmeow.md) ("Licence"), and pull requests
#3 and #4, which merged the research and the bootstrap specs. Decided by the project owner.

## Question

The WhatsApp library the daemon is built on links a GPL-3.0 dependency. How are the repository and
the binaries it ships licensed?

## Constraints

- The library itself is MPL-2.0, but it links `go.mau.fi/libsignal`, which is GPL-3.0, so any
  distributed daemon binary is a GPL-3.0 combined work (research note, PR #3).
- The research asked for the answer to be stated in the README and the spec before any binary
  ships, with a licence check in CI so that a new dependency cannot change it silently.

## Options

### A: Source MIT; daemon binaries under GPL-3.0 with a source offer and notices; CLI MIT
- **Buys:** The repository's source and the CLI stay MIT. The binaries meet the GPL-3.0 terms of
  the combined work.
- **Costs:** Every platform package carries the licence text, a notices file and a source
  statement, and CI needs a licence check to keep that true.

### B: Relicense the whole repository GPL-3.0
- **Buys:** Not recorded.
- **Costs:** The source and the CLI lose MIT. The sources record nothing further.

### C: Ship no binaries; users build the daemon from source
- **Buys:** No binary is distributed, so nothing is distributed as a combined work.
- **Costs:** Every user needs a Go toolchain to build the daemon.

## Choice

A. The research suggested it and PR #4 listed it among the bootstrap decisions ("Daemon binaries
ship under GPL-3.0 with notices; source and CLI stay MIT"). The reason it won over the others is
not recorded beyond that suggestion.

- B lost: reason not recorded.
- C lost: reason not recorded. The distribution spec's stated aim, one install command with no Go
  toolchain, could not be met under it.

Consequences: the platform packages are GPL-3.0-only while the main package is MIT, and a CI
licence gate with an allow-list guards the position.

## Revisit if

- The GPL-3.0 dependency is replaced or relicensed, so that a daemon binary is no longer a GPL-3.0
  combined work.
