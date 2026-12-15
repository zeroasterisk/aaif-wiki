---
type: pattern
title: Proposal/Execution Split
description: Architectural governance pattern separating probabilistic agent intent,
  authorization decisions, and workflow execution into distinct, auditable roles.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/patterns/proposal-execution-split.md
tags:
- workflows
- patterns
- governance
- security
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:54:28.807039+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/patterns/proposal-execution-split.md
  author: Zayne Turner
  last_modified: '2026-11-05T08:39:07-08:00'
---

# Overview

The Proposal/Execution Split pattern addresses the risks of granting autonomous write capabilities to probabilistic AI models[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2]. It enforces a tripartite separation of responsibility: the agent acts as a proposer generating immutable data; an authorization authority (a human operator or deterministic policy engine) validates the proposal; and a workflow-controlled executor executes the approved action[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2].

This separation guarantees that authorization binds to the exact data payload rather than a broad permission grant, mitigating risks stemming from non-deterministic behavior, credential exfiltration, and ambiguous audit trails[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2].

# Architecture / Specification

The pattern establishes three distinct operational roles[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2]:
- **Proposer (Agent):** Investigates state and generates candidate proposal data. It has no access to credentials or capabilities that cause protected side-effects.
- **Authorization Authority (Gate):** Evaluates the specific proposal against human sign-off criteria or deterministic policy checks. If authorization fails or expires, the system fails closed.
- **Executor (System):** A workflow-governed runner holding execution credentials that enacts only the exact approved payload.

### Invariants
- The agent proposes immutable data, not directly executable actions[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2].
- Execution authority resides exclusively with the workflow executor; the agent cannot invoke the target capability[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2].
- Authorization evidence binds cryptographically or structurally to the exact version and payload evaluated[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2].
- The system of record logs each phase: intent generation, authorization decision, and execution effect[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2].

# References

- [Single-Agent Process with Human Approval](../architectures/single-agent-human-approval.md)
- [Bounded Autonomous Remediation](../architectures/bounded-autonomous-remediation.md)
- [Human Approval Gate](human-approval-gate.md)
- [Durable Wait](durable-wait.md)

[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2]: Pattern: Proposal/Execution Split.
