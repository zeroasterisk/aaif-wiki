---
type: pattern
title: Bounded Convergence Loop
description: Iterative workflow pattern executing agent attempts within strict budget
  limits while delegating convergence decisions to an independent deterministic gate.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/patterns/bounded-convergence-loop.md
tags:
- pattern
- loop
- retry
- workflow
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:08:56.389359+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/patterns/bounded-convergence-loop.md
  author: Mario Zagar
  last_modified: '2026-11-05T08:39:35-08:00'
---

# Overview

The Bounded Convergence Loop is an orchestration pattern for iteratively refining agent attempts on bounded operational problems until an independent acceptance condition passes or configured failure and escalation limits are reached.[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8]

Many automated business tasks (such as type fixes, linting, and dependency reconciliations) cannot reliably converge in a single pass. This pattern provides structured iteration while preventing runaway loops, budget depletion, or self-declared success by grounding convergence in an external deterministic gate.[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8]

# Architecture / Specification

### Invariants

- **Bounded Task Contract:** The task has explicit scope, allowed tools, and acceptance criteria defined prior to loop execution.[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8]
- **External Convergence Authority:** The agent cannot certify its own completion; every attempt is judged by a [Deterministic Acceptance Gate](deterministic-acceptance-gate.md).[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8]
- **Strict Multi-Dimensional Budget:** Iterations are bounded by explicit attempt counts, cost limits, and execution timeouts.[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8]
- **Stateful Resumption:** In the event of system restart or failure, attempt state and accumulated costs are resumed from durable records rather than reset.[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8]
- **Guaranteed Non-Success Handling:** Exhaustion of retry limits immediately triggers an auditable failure, abstention, or escalation path.[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8]

# Lifecycle History

- Formulated and merged into the Workflows and Process Integration Working Group pattern catalog.[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8]

# References

- [Bounded Autonomous Remediation](../architectures/bounded-autonomous-remediation.md)
- [Deterministic Acceptance Gate](deterministic-acceptance-gate.md)
- [Proposal/Execution Split](proposal-execution-split.md)
- [Durable Wait](durable-wait.md)

[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8]: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/patterns/bounded-convergence-loop.md
