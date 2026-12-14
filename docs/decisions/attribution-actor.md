---
type: Decision
title: Attribution actor for AI-authored KB entries
description: AI-authored entries use omp-agent/glm-5.3 in generated.by, never a borrowed tool placeholder like claude-code/1.0.
tags:
  - decision
  - okf
  - attribution
  - agent-conventions
generated:
  by: omp-agent/glm-5.3
  at: "2026-12-13T00:00:00-08:00"
---

# Attribution actor for AI-authored KB entries

## Context

Every AI-authored doc in this KB originally carried `generated.by: claude-code/1.0`,
even though the producing agent was oh-my-pi (omp) running GLM 5.3. The string came
from the okf skill bundle's canned example actor, which declares a single
"bundle agent" without knowing which agent is actually running. OKF only validates
the *shape* of the actor (`<producer>/<version>`), not its truth, so the
misattribution passed lint silently.

## Decision

1. AI-authored content in this KB is attributed to the **actual producing agent**
   as `<producer>/<version>`. For this project's agent sessions that actor is
   **`omp-agent/glm-5.3`** (oh-my-pi driving GLM 5.3). A different model under omp
   gets its own actor string (e.g. `omp-agent/<model>`).
2. Never copy an actor string from a skill doc, template, or another project's KB.
   The skill's example actor describes *that* bundle's wiring, not this session.
3. `human:<id>` remains reserved for prose a person actually wrote;
   `process:<id>` for non-agent tooling. Do not attribute agent output to the user.

## Consequences

- Attribution frontmatter is truthful and auditable; trust-tier derivation
  (`okf trust`) reads correctly.
- Agents must know their own producer/model when writing `generated.by`. If the
  running agent cannot determine it, the session is misconfigured — flag it rather
  than guessing.
- Existing entries were migrated from `claude-code/1.0` to `omp-agent/glm-5.3`
  (2026-12-13); see `log.md`.
