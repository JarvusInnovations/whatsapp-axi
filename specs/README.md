# Specs

This project is spec-driven. Files in `specs/` describe what **should be true** of whatsapp-axi:
its architecture, behaviours, commands, errors and security rules. They are the source of truth.
The method is the **specops** skill, vendored in
[`.agents/skills/specops/`](../.agents/skills/specops/SKILL.md).

- **Specs lead.** Behaviour changes start as a spec change; code is brought into conformance after.
  Drift between a spec and the code is a bug.
- **Plans bridge specs to code.** Each chunk of work is a file in [`plans/`](../plans/) that names
  the specs it implements and how it will be validated.
- **Decision records hold the reasoning.** Where real alternatives were weighed, the options and
  why one won are in [`decisions/`](decisions/), one file per question (`NNNN-slug.md`). A record
  never states current behaviour; where a record and a spec disagree, the spec holds. A rule a
  record shaped links to it in one line. List and check them with
  `.agents/skills/specops/scripts/specops decisions`.

Start with [`architecture.md`](architecture.md), which maps the rest.

## Layout

The specs are flat files, one per area:

| File | Covers |
| --- | --- |
| [`principles.md`](principles.md) | the project-wide trade-offs; each spec's `## Principles` section names the ones it rests on |
| [`architecture.md`](architecture.md) | the two programs, one daemon per account, the files, what is left to consumers |
| [`conventions.md`](conventions.md) | how the tool family's house style applies here, and each departure |
| [`scopes.md`](scopes.md), [`identity.md`](identity.md), [`events.md`](events.md) | what is kept, ids, the event sequence and wake file |
| [`daemon.md`](daemon.md), [`socket-protocol.md`](socket-protocol.md) | the daemon's states and lifecycle, and the socket it answers on |
| [`sending.md`](sending.md), [`cli.md`](cli.md) | sending and its limits, and the commands |
| [`security.md`](security.md), [`distribution.md`](distribution.md) | the security rules and their tests, and packaging, licence and releases |
| [`decisions/`](decisions/) | decision records |

Research that fed the first specs is in [`docs/research/`](../docs/research/). It is input, not a
spec: where the two disagree, the spec is what holds.
