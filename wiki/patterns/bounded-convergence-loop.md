---
type: pattern
title: Bounded Convergence Loop
description: Iterative workflow pattern executing agent attempts within strict budget
  limits while delegating success evaluation to an independent gate.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/patterns/bounded-convergence-loop.md
tags:
- patterns
- workflows
- orchestration
- convergence
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T09:52:23.798103+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-dc0b08806fbd-19da1bf0
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/patterns/bounded-convergence-loop.md
  author: Mario Zagar
  last_modified: '2026-08-28T22:42:47-04:00'
- id: evt-wg-workflows-and-process-integration-file-7443f6b14b82-702c4424
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/README.md
  author: Mario Zagar
  last_modified: '2026-08-28T22:42:47-04:00'
---

# Overview
The Bounded Convergence Loop is a workflow orchestration pattern that safely executes iterative, agent-assisted tasks until an independent deterministic check passes or stopping criteria are reached[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-19da1bf0]. It prevents runaway agent execution by forbidding model self-assessment, bounding task scopes, and strictly enforcing iteration, cost, and time budgets[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-19da1bf0].

# Architecture / Specification
The loop coordinates several capability components across defined invariants[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-19da1bf0]:
- **Scope & Task Admission**: Admits a single bounded task with explicit pre-declared tools, permissions, and acceptance conditions[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-19da1bf0].
- **Agent Work Area**: The agent attempts remediation within a restricted workspace without authority to declare completion[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-19da1bf0].
- **Deterministic Evaluation**: A [Deterministic Acceptance Gate](deterministic-acceptance-gate.md) independently evaluates each candidate result against reproducible criteria[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-19da1bf0].
- **Budget Control**: Retry logic evaluates attempt counts, elapsed time, and cost budgets; exhausted budgets force immediate escalation, abstention, or failure[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-19da1bf0].
- **State Persistence**: The workflow records attempt numbers and gate outcomes to ensure safe resumption without resetting budgets after restarts[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-19da1bf0].

This pattern serves as a foundational building block for [Bounded Autonomous Remediation](../architectures/bounded-autonomous-remediation.md)[^evt-wg-workflows-and-process-integration-file-7443f6b14b82-702c4424].

[^evt-wg-workflows-and-process-integration-file-7443f6b14b82-702c4424]: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/README.md
[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-19da1bf0]: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/patterns/bounded-convergence-loop.md
