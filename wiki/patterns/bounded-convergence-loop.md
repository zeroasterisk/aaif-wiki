---
type: pattern
title: Bounded Convergence Loop
description: Iterative workflow pattern executing agent attempts within strict budget
  limits while delegating success determination to an independent gate.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/patterns/bounded-convergence-loop.md
tags:
- patterns
- loop
- convergence
- workflows
- remediation
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:24:53.074107+00:00'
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
The Bounded Convergence Loop is an iterative workflow orchestration pattern that enables an agent to iteratively diagnose, attempt repairs, and refine work until meeting a declared acceptance condition or exhausting defined boundaries.[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-19da1bf0] It mitigates the risk of runaway iteration, excessive API expenditures, and unintended drift by enforcing explicit budget caps and stripping the agent of authority to judge its own convergence.[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-19da1bf0]

# Architecture / Specification
The pattern is a foundational building block for [Bounded Autonomous Remediation](../architectures/bounded-autonomous-remediation.md), coordinating iterative reasoning within deterministic workflow constraints.[^evt-wg-workflows-and-process-integration-file-7443f6b14b82-702c4424]

## Operational Flow
1. **Admit Bounded Task:** The workflow admits a bounded task with pre-declared scope, tool permissions, context, and acceptance conditions.[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-19da1bf0]
2. **Agent Execution:** The agent performs scoped, permitted actions within an isolated environment.[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-19da1bf0]
3. **Deterministic Evaluation:** A [Deterministic Acceptance Gate](deterministic-acceptance-gate.md) evaluates the candidate output independently.[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-19da1bf0] If accepted, the workflow exits to a controlled effect application.[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-19da1bf0]
4. **Budget and Retry Assessment:** If not accepted, workflow logic assesses retry criteria against budget bounds (iteration limit plus time or cost limits).[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-19da1bf0] If budget remains, another attempt begins; otherwise, the workflow escalates, stops, or logs failure.[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-19da1bf0]

## Invariants
- Scope, tool permissions, and acceptance conditions must be established prior to loop execution.[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-19da1bf0]
- The agent cannot declare its own convergence; an independent gate must evaluate every attempt.[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-19da1bf0]
- Every retry requires an explicit budget consisting of an iteration limit and at least one of time or cost limits.[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-19da1bf0]
- Workflow restarts must resume from recorded state and attempt counts rather than resetting budget counters.[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-19da1bf0]
- Results passing technical checks but violating scope cannot advance to protected execution.[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-19da1bf0]

Related patterns include [Proposal/Execution Split](proposal-execution-split.md) and [Durable Wait](durable-wait.md).

# References
- [AAIF Workflows & Process Integration WG - Bounded Convergence Loop](https://github.com/aaif/wg-workflows-and-process-integration)[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-19da1bf0]

[^evt-wg-workflows-and-process-integration-file-7443f6b14b82-702c4424]: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/README.md
[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-19da1bf0]: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/patterns/bounded-convergence-loop.md
