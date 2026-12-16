---
okf_version: "0.2"
---

# knowledgebase knowledge base

This is the working knowledge base for the knowledgebase project, conforming to the
[Open Knowledge Format (OKF) v0.2](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md).

It consolidates working knowledge about the project: what knowledgebase is, how it is
structured, decisions and their rationale, recurring patterns, and plans.
It is authored by people and agents and meant to be read by both.

## For agents (policy)

This section is the single source of truth for how agents should use this knowledge
base. Tooling injects it into context automatically, so it does not depend on
`CLAUDE.md`/`AGENTS.md` being picked up.

Agents wired to this knowledge base:

* **opencode** — via the `instructions` array in `.opencode/opencode.jsonc`.
* **oh-my-pi** — via the `.omp/extensions/kb-hooks.ts` extension (injects this index
  at session start, nudges after KB-relevant edits, and fires a once-per-session
  stop reminder).

**Consult before acting.** Before working on a task, scan the entries below and
read any concept/decision/pattern doc relevant to what you are about to change.
Prefer the recorded decision or pattern over re-deriving one. This index is the
map; read the specific doc on demand rather than guessing.

**Update after acting.** Update the knowledge base when a change would make an
existing entry wrong or leave a new fact unrecorded. In particular:

* A new architectural decision or a change to startup/threading →
  add or update a [decision](decisions/index.md) and relevant concept docs.
* A new recurring convention → add a [pattern](patterns/index.md).
* A new concept or architectural understanding → add a [concept](concepts/index.md).
* A forward-looking plan or roadmap item → add a [plan](plans/index.md).
* An external source or spec referenced by the KB → add a [reference](references/index.md).

Concept docs require YAML frontmatter with a `type` field; `index.md` and
`log.md` are reserved. When you add a doc, add a one-line pointer to the matching
category index below and a line to [`log.md`](log.md). If you deliberately decide
*not* to record a change, that is fine — the policy is judgement, not a mandate
to touch the KB on every edit.

**Attribution.** When you author or substantially rewrite an entry, set
`generated.by` to the actual producing agent (`<producer>/<version>`, e.g.
`omp-agent/glm-5.3` for oh-my-pi running GLM 5.3) — never a placeholder from a
skill doc or another bundle. See the
[attribution decision](decisions/attribution-actor.md). `human:<id>` stays
reserved for prose a person actually wrote.

## Concepts

* [Concepts index](concepts/index.md) - Neptune MACH 10 R900i meter; passive RTL-SDR monitoring of its R900 endpoint; Neptune mobile data collector.

## Decisions

* [Decisions index](decisions/index.md) - Attribution actor for AI-authored entries: use the real producing agent (e.g. `omp-agent/glm-5.3`), not a borrowed placeholder.

## Patterns

* [Patterns index](patterns/index.md) - _(empty — add pattern docs here)_

## Plans

* [Plans index](plans/index.md) - Water Meter Production System: the build plan for the meter-reader prototype as a production system; Water Meter Implementation Plan: epics, issues, dependencies, and milestones for executing it in the meturr repo.

## References

* [OKF spec](references/okf-spec.md) - pointer to the Open Knowledge Format v0.2 specification.
