---
status: accepted
date: 2026-11-15
supersedes: []
superseded_by:
governs:
  - specs/architecture.md#the-two-programs
  - specs/cli.md
---

# 0004: With the daemon down, the CLI fails with the start command

This record was written after the fact, on 2026-12-25, from the sources cited here: the research
notes [`docs/research/daemon-and-socket.md`](../../docs/research/daemon-and-socket.md) ("CLI
behaviour when the daemon is down") and
[`docs/research/open-questions.md`](../../docs/research/open-questions.md) (Q24), and pull request
#4, which merged the bootstrap specs. Decided by the project owner.

## Question

What does a daemon-backed CLI command do when the account's daemon is not running?

## Constraints

- The WhatsApp connection has to stay up to receive messages, so the daemon must run all the time
  whatever the CLI does.
- The daemon is the only writer of an account's files.

## Options

### A: A structured error naming the fix command
- **Buys:** Predictable and agent-friendly; no hidden processes.
- **Costs:** One extra step for the user.

### B: Read-only commands read the files directly
- **Buys:** Reads work while the daemon is down.
- **Costs:** Two code paths; WAL and locking contention with a live daemon; the Node CLI needs its
  own SQLite driver; the CLI becomes coupled to the library's table schema.

### C: Auto-start a detached daemon
- **Buys:** Seamless first use.
- **Costs:** The daemon escapes the supervisor (no restart, logs go nowhere); two CLIs can race to
  spawn it; a surprise long-lived process.

### D: Socket activation (a systemd `.socket` unit, or launchd `Sockets`)
- **Buys:** The supervisor owns the socket path and permissions; the daemon starts on first
  connect.
- **Costs:** systemd's socket and directory modes default open and must be tightened; launchd needs
  a C API, so CGO; and on-demand start alone loses messages until first use.

## Choice

A. The research weighed the four with the pros and cons above; the spec took A and states that the
CLI never opens the daemon's files.

- B lost on its costs above, and on the rule that the CLI never opens the daemon's files.
- C lost: reason not recorded beyond its costs above.
- D lost because it cannot work alone: the daemon has to run all the time to receive messages
  (research Q24).

Consequences: the "not running" error names the command that fixes it, which differs for an
account installed as a service and one that is not.

## Revisit if

- WhatsApp offers a way to receive messages without a connection held open, so on-demand start
  stops losing messages.
