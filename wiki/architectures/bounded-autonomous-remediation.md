---
type: architecture
title: Bounded Autonomous Remediation
description: Job-oriented reference architecture resolving bounded operational tasks
  through iterative agent attempts governed by deterministic acceptance gates and
  safe escalation.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/architectures/bounded-autonomous-remediation.md
tags:
- architecture
- remediation
- deterministic-gate
- workflow
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:08:56.389359+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/architectures/bounded-autonomous-remediation.md
  author: Mario Zagar
  last_modified: '2026-11-05T08:39:35-08:00'
---

# Overview

Bounded Autonomous Remediation is a job-oriented reference architecture designed to resolve a single, clearly bounded operational problem without requiring human sign-off for every iteration, while maintaining strict fences around what the agent can modify and requiring deterministic evidence before any effect is committed.[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e]

The architecture applies when a business task has a declared scope, permitted tools, finite iteration or cost budgets, and an independently verifiable acceptance condition where the resulting effect is reversible or low impact.[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e] Typical applications include automated pull request remediation, lint and dependency updates, draft record reconciliation, and configuration correction batches.[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e]

# Architecture / Specification

### Pattern Composition

The architecture composes three core workflow patterns:
1. [Bounded Convergence Loop](../patterns/bounded-convergence-loop.md): Coordinates bounded attempts, passing candidate outputs to verification gates and managing retry budgets.
2. [Deterministic Acceptance Gate](../patterns/deterministic-acceptance-gate.md): Dispassionately evaluates candidate results against declared acceptance criteria and target scope limits.
3. [Proposal/Execution Split](../patterns/proposal-execution-split.md): Ensures the agent only generates candidate proposals, reserving external side effects for workflow-controlled executors.

### Architectural Invariants

- **Bounded Autonomy:** The agent operates within an isolated or non-authoritative work area with strictly provisioned credentials, tools, and execution budgets.[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e]
- **Independent Acceptance:** Convergence is never determined by model self-assessment; a deterministic gate must validate the result.[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e]
- **Controlled Effect:** The external effect executor is isolated from the agent and executes only after gate acceptance and scope validation.[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e]
- **Safe Non-Convergence:** When attempts exhaust their budget or encounter invalid scope, the run terminates in an auditable terminal state and escalates to human-managed queues.[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e]

# Lifecycle History

- Authored and merged as a draft reference architecture within the Workflows and Process Integration Working Group to serve as an automated counterpart to [Single-Agent Human Approval](single-agent-human-approval.md).[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e]

# References

- [Single-Agent Process with Human Approval](single-agent-human-approval.md)
- [Bounded Convergence Loop](../patterns/bounded-convergence-loop.md)
- [Deterministic Acceptance Gate](../patterns/deterministic-acceptance-gate.md)
- [Proposal/Execution Split](../patterns/proposal-execution-split.md)

[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e]: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/architectures/bounded-autonomous-remediation.md
