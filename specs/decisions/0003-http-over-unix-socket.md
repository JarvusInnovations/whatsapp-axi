---
status: accepted
date: 2026-11-15
supersedes: []
superseded_by:
governs:
  - specs/socket-protocol.md#framing
---

# 0003: HTTP/1.1 with JSON bodies over the daemon's Unix socket

This record was written after the fact, on 2026-12-25, from the sources cited here: the research
notes [`docs/research/daemon-and-socket.md`](../../docs/research/daemon-and-socket.md) ("Framing /
protocol shortlist") and [`docs/research/open-questions.md`](../../docs/research/open-questions.md)
(Q23), the reason stated in `specs/socket-protocol.md`, and pull request #4, which merged the
bootstrap specs. Decided by the project owner.

## Question

What protocol do the CLI (Node) and the daemon (Go) speak over the local socket?

## Constraints

- Streaming is needed: `events --follow`, and linking, where the pairing code comes first and
  success up to about 160 seconds later.
- The CLI is Node and the daemon is Go; every dependency on either side has a cost.

## Options

### A: Line-delimited JSON (custom)
- **Buys:** Standard library on both sides; streaming is natural; no dependency.
- **Costs:** Several in-flight calls on one connection need request ids; debugging means typing
  JSON into `socat`.

### B: JSON-RPC 2.0
- **Buys:** A defined envelope; server-to-client notifications for streaming.
- **Costs:** A library on each side (small); the client has to multiplex responses and
  notifications; debugging means a hand-typed envelope.

### C: gRPC over the Unix socket
- **Buys:** First-class server streaming and per-request multiplexing.
- **Costs:** Heavy on the Node side (about 2.5 MB plus proto loading), codegen or proto loading,
  and debugging needs `grpcurl` with protos or reflection.

### D: HTTP/1.1 over the Unix socket
- **Buys:** Built into Go and Node; streaming as a chunked NDJSON response; per-request
  multiplexing; `curl --unix-socket` to debug; a `/v1/` path prefix for versioning.
- **Costs:** None recorded in the research.

## Choice

D. The spec's reason: both sides have it built in, a streaming response is natural, and a person
can debug it with `curl --unix-socket`.

- A lost: its specific reason is not recorded; of the three stated grounds it lacks only the
  `curl` debugging.
- B lost on needing a library on both sides, per the stated grounds.
- C lost on needing a library on both sides and its weight, per the stated grounds.

## Revisit if

- The CLI stops being Node or the daemon stops being Go, so that HTTP is no longer built into both.
