# Plans

`plans/` holds the work in flight. Specs describe state (what should be true); plans describe
motion (how we get there next). Each plan is one file, `plans/<slug>.md`, with YAML frontmatter
(`status`, `depends`, `specs`, optional `awaits`, `issues` and `pr`) and the sections Scope,
Implements, Approach, Validation, Risks, Notes and Follow-ups. A plan freezes at `status: done`
when its PR merges, and becomes the record of what was built. The issue tracker, not `plans/`, is
the backlog.

The full protocol (statuses, the closeout commit, the Follow-ups taxonomy) is in the specops
skill: [`.agents/skills/specops/references/plans-protocol.md`](../.agents/skills/specops/references/plans-protocol.md).

The frontmatter is the only source of status and dependencies; this file keeps no table. Query it:

- Dashboard: `.agents/skills/specops/scripts/specops`
- What is ready next: `.agents/skills/specops/scripts/specops next`
- The graph: `.agents/skills/specops/scripts/specops dag`
- In flight: `grep -l '^status: in-progress' plans/*.md`
- Done: `grep -l '^status: done' plans/*.md`

The first set of plans follows the bootstrap specs; `daemon-core` has no prerequisites.
