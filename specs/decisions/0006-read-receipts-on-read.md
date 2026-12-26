---
status: accepted
date: 2026-11-15
supersedes: []
superseded_by:
governs:
  - specs/daemon.md#receipts-and-typing
---

# 0006: Read receipts follow the consumer's reading, not the daemon's keeping

This record was written after the fact, on 2026-12-25, from the sources cited here: pull request
#4 (the bootstrap specs, which sent read receipts when a message was kept), pull request #14 (which
changed the default), the research note
[`docs/research/open-questions.md`](../../docs/research/open-questions.md) (Q18), and the reason
stated in `specs/daemon.md` and `specs/principles.md`. Decided by the project owner.

## Question

When does a kept incoming message show as read (blue ticks) to its sender?

## Constraints

- A read receipt is a statement to another person about what happened.
- Delivery receipts are sent for every message regardless, and are not part of this question.

## Options

### A: On keep: mark a message read when the daemon keeps it
- **Buys:** No action needed from the consumer.
- **Costs:** The sender sees "read" for a message that nobody, person or bot, has read yet.

### B: On read: mark a message read only when a consumer marks it, while reading or explicitly
- **Buys:** The ticks mean the consumer has the message.
- **Costs:** The consumer has to ask, with `mark_read` or a mark command.

### C: Off: never send read receipts
- **Buys:** Nothing is signalled about reading at all.
- **Costs:** A sender never learns a message was read.

## Choice

B, as the default, replacing A, which the bootstrap specs (PR #4) had chosen. The reason, from the
daemon spec: what other people see should match what the account's user has actually done; a
person, or a bot, has not read a message just because a daemon stored it.

- A lost for that reason. It stays available as a setting.
- C lost as a default: reason not recorded. It stays available as a setting.

## Revisit if

- Not recorded in the sources. The reason above stops holding only if a read receipt stops being
  a statement to the sender about what the account's user has done.
