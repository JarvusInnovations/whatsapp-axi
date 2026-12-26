---
status: accepted
date: 2026-11-15
supersedes: []
superseded_by:
governs:
  - specs/distribution.md#packages
---

# 0005: Deliver the daemon as per-platform optional dependencies, with no install script

This record was written after the fact, on 2026-12-25, from the sources cited here: the research
notes [`docs/research/distribution.md`](../../docs/research/distribution.md) ("The per-platform
optionalDependencies pattern", "GoReleaser", "Implications for the spec") and
[`docs/research/open-questions.md`](../../docs/research/open-questions.md) (Q3, Q24b), and pull
request #4, which merged the bootstrap specs. Decided by the project owner.

## Question

How does installing the npm package put a working daemon binary on the machine?

## Constraints

- The aim is one install command that gives a working CLI and daemon on a supported platform, with
  no Go toolchain.
- Recent package managers do not run dependency install scripts unless allow-listed, and some
  users install with `--ignore-scripts`.

## Options

### A: Per-platform packages as optional dependencies, restricted by `os` and `cpu`
- **Buys:** The package manager installs only the one that fits; nothing runs at install time, so
  it survives `--ignore-scripts` and script-blocking package managers. A Go binary already ships
  this way elsewhere.
- **Costs:** One package per platform plus the main one; `--omit=optional` or a lockfile from
  another platform can leave the binary missing, which the CLI has to report.

### B: A post-install script that downloads the binary (GoReleaser's npm model)
- **Buys:** One package; GoReleaser can build it.
- **Costs:** Fails under `--ignore-scripts` and script-blocking package managers; its npm support
  is in the paid edition only.

### C: A, with a post-install fallback that fetches a missing platform package
- **Buys:** Extra robustness when the optional package was not installed.
- **Costs:** An install script again, with the same exposure as B where scripts are blocked.

### D: No prebuilt binaries in the first releases; a local Go build
- **Buys:** No packaging work before the first release.
- **Costs:** Every user needs Go, against the aim above.

## Choice

A. The research's reading: optional dependencies survive `--ignore-scripts` and script-blocking
package managers, and a post-install model does not.

- B lost for that reason.
- C lost: the research called a post-install fallback "optional extra robustness, not the
  primary path"; why it was left out altogether is not recorded.
- D lost: reason not recorded beyond the aim of no Go toolchain.

Consequences: the CLI finds the binary in a fixed order and names the missing platform package when
none is found; trusted publishing needs a one-time manual first publish of each package.

## Revisit if

- Package managers stop skipping optional dependencies whose `os` and `cpu` do not match, or stop
  installing them when install scripts are blocked.
