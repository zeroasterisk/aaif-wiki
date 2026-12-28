---
type: pattern
title: Proposal/Execution Split
description: Architectural governance pattern separating probabilistic agent intent,
  authorization decisions, and workflow-controlled execution at the protected-effect
  boundary.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/patterns/proposal-execution-split.md
tags:
- pattern
- governance
- authorization
- audit
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:08:56.389359+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/patterns/proposal-execution-split.md
  author: Zayne Turner
  last_modified: '2026-11-05T08:39:07-08:00'
---

# Overview

The Proposal/Execution Split is an architectural governance pattern that enforces authorization and attribution at the protected-effect boundary by decoupling the generation of probabilistic agent proposals from the authority to authorize them and the mechanism to execute them.[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2]

Because language models are inherently probabilistic, granting them direct access to execute high-impact or audited operations removes accountability.[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2] This pattern establishes three distinct roles: the proposer (an agent that outputs immutable data representing desired action), the authorization authority (a human principal or deterministic policy gate), and the executor (a workflow-controlled system component that carries out the authorized payload).[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2]

# Architecture / Specification

### Core Invariants

1. **Intent is Data, Not Execution:** The agent produces an immutable proposal record, never an invocation of the protected effect directly.[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2]
2. **Independent Authorization:** An authorization authority decides whether the exact candidate proposal may proceed; missing, expired, or invalid decisions fail closed.[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2]
3. **Isolated Executor:** The executor is controlled exclusively by the workflow harness and cannot be directly invoked by the proposing agent.[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2]
4. **Independent Evidence Records:** The system of record separately captures the proposal payload, the authorization evidence and authority identity, and the execution outcome.[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2]

# Lifecycle History

- Standardized by the Workflows and Process Integration Working Group as a foundational security and governance pattern applied across reference architectures.[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2]

# References

- [Single-Agent Process with Human Approval](../architectures/single-agent-human-approval.md)
- [Bounded Autonomous Remediation](../architectures/bounded-autonomous-remediation.md)
- [Human Approval Gate](human-approval-gate.md)
- [Durable Wait](durable-wait.md)

[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2]: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/patterns/proposal-execution-split.md
