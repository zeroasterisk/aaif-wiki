---
type: pattern
title: Bounded Convergence Loop
description: Iterative workflow pattern executing agent attempts within strict budget
  limits while delegating success evaluation entirely to an independent deterministic
  gate.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/patterns/bounded-convergence-loop.md
tags:
- workflows
- patterns
- loops
- budgeting
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:54:28.807039+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/patterns/bounded-convergence-loop.md
  author: Mario Zagar
  last_modified: '2026-11-05T08:39:35-08:00'
---

# Overview

The Bounded Convergence Loop pattern provides a structured framework for tasks that cannot be reliably accomplished in a single attempt, such as automated bug fixes, lint adjustments, or documentation updates[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8]. It allows an agent to iterate—diagnosing, altering, and testing—without allowing unbounded execution loops or letting the model certify its own success[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8].

Convergence is determined exclusively by an independent [Deterministic Acceptance Gate](deterministic-acceptance-gate.md). When configured retry or resource limits are reached, the loop safely terminates into an escalation or audited failure[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8].

# Architecture / Specification

The loop executes under workflow engine control according to these operational stages[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8]:
1. **Admit Bounded Task:** Enforces declared scope, tool boundaries, and convergence criteria prior to execution.
2. **Agent Attempt:** The agent carries out permitted actions inside an isolated work area.
3. **Deterministic Evaluation:** A gate executes automated checks against the candidate output.
4. **Branch Decision:** If accepted and scope-valid, execution proceeds to the controlled effect; if unaccepted, the loop checks whether configured retry budgets remain.
5. **Safe Non-Convergence:** If budgets are exhausted, the workflow triggers recorded escalation or termination.

### Invariants
- Pre-declared budgets: Every execution requires an iteration limit and at least a time or financial cost ceiling[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8].
- External convergence: The agent cannot declare its own work successful; gate evaluation is strictly external[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8].
- Durable attempt history: Attempts, gate outputs, and budget consumption are persisted across process restarts to prevent repeated runs or budget resets[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8].

# References

- [Deterministic Acceptance Gate](deterministic-acceptance-gate.md)
- [Bounded Autonomous Remediation](../architectures/bounded-autonomous-remediation.md)
- [Proposal/Execution Split](proposal-execution-split.md)
- [Durable Wait](durable-wait.md)

[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8]: Pattern: Bounded Convergence Loop.
