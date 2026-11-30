---
type: pattern
title: Proposal/Execution Split
description: Architectural governance pattern separating intent proposal, authorization
  decisions, and workflow execution into distinct, independently auditable roles.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/reporting/2026-09-report.md
tags:
- pattern
- workflows
- governance
- authorization
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:31:04.179876+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/reporting/2026-09-report.md
  author: Yaron Schneider
  last_modified: '2026-11-05T08:38:51-08:00'
- id: evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/patterns/proposal-execution-split.md
  author: Zayne Turner
  last_modified: '2026-11-05T08:39:07-08:00'
---

# Overview
The Proposal/Execution Split is an architectural pattern that enforces authorization and attribution boundaries when intent originates from a probabilistic agent[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2]. It divides workflow progression into three distinct roles: the proposer (agent generating data), the authorization authority (human or policy evaluating the exact proposal), and the executor (system enacting the authorized payload)[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2].

By separating intent from execution, the pattern ensures that models never directly hold execution credentials or capabilities for protected operations[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2].

# Architecture / Specification
The pattern establishes clear responsibilities across three execution stages:
1. **Proposer (Agent)**: Generates an immutable proposal data payload rather than directly executing actions. The agent lacks access to protected execution credentials[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2].
2. **Authorization Authority (Gate)**: Evaluates the exact proposal data against human judgment or versioned policy rules. Absent, expired, or invalid decisions default to closed status[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2].
3. **Executor (Workflow-Controlled System)**: An execution capability uninvokable by the agent that receives the approved payload and executes the external effect idempotently[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2].

### Usage in Reference Architectures
This pattern serves as a foundational building block for:
- [Single-Agent Process with Human Approval](../architectures/single-agent-human-approval.md)[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2]
- [Bounded Autonomous Remediation](../architectures/bounded-autonomous-remediation.md)[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2]

# Lifecycle History
Authored under the Reference Architectures workstream of the [Workflows & Process Integration Working Group](../working-groups/workflows-and-process-integration.md), this pattern formalized the structural separation of intent and effect for probabilistic agentic workflows[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e][^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2].

[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e]: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/reporting/2026-09-report.md
[^evt-wg-workflows-and-process-integration-file-e3cb5264d4e0-832c48c2]: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/patterns/proposal-execution-split.md
