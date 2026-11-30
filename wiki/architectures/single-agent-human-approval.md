---
type: architecture
title: Single-Agent Process with Human Approval
description: Reference architecture executing a human-approved operation where an
  agent prepares a proposal, a human authorizes it, and a controlled executor enacts
  the protected effect.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/reporting/2026-09-report.md
tags:
- architecture
- workflows
- human-in-the-loop
- reference-architecture
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:31:04.179876+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/reporting/2026-09-report.md
  author: Yaron Schneider
  last_modified: '2026-11-05T08:38:51-08:00'
- id: evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/architectures/single-agent-human-approval.md
  author: Zayne Turner
  last_modified: '2026-11-05T08:39:07-08:00'
---

# Overview
The Single-Agent Process with Human Approval is an AAIF reference architecture serving human-approved operations where a probabilistic agent prepares a proposed action, an authorized human reviews and decides upon it, and a workflow-controlled executor applies the protected effect[^evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7]. The architecture introduces a structural break between proposal generation and execution, preventing the agent from possessing credentials or invoking capabilities that enact external state changes[^evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7].

It is designed for enterprise workflows whose side effects carry financial, operational, or legal liability—such as issuing customer refunds, provisioning infrastructure, altering database schemas, or dispatching external communications[^evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7].

# Architecture / Specification
The architecture is composed from three core patterns:
- [Proposal/Execution Split](../patterns/proposal-execution-split.md): Enforces separation between intent generation, authorization decisions, and execution capabilities[^evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7].
- [Human Approval Gate](../patterns/human-approval-gate.md): Binds an explicit, recorded human decision to the immutable proposal payload[^evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7].
- [Durable Wait](../patterns/durable-wait.md): Preserves execution state across asynchronous approval delays that may span hours or days without active process execution[^evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7].

### Core Invariants
1. **No Protected Effect Without Human Approval**: Execution requires explicit approval of the exact proposal payload without unvetted model revisions[^evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7].
2. **Resilience to Delays and Crashes**: State persists across restarts or deployments, avoiding duplicate executions or lost pending decisions[^evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7].
3. **Auditable Attribution**: Every run terminates in a deterministic state with full provenance linking proposer, approver, and executor in the system of record[^evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7].

Workflow inputs enter as a "business task" (the overarching request or problem), which is decomposed and processed through discrete [activities](../taxonomy/activity.md)[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e][^evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7].

# Lifecycle History
The reference architecture was developed within the Reference Architectures workstream of the [Workflows & Process Integration Working Group](../working-groups/workflows-and-process-integration.md)[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e]. It passed unanimous approval at the September 17, 2026 plenary meeting and merged to main, followed by a terminology alignment update in PR #50 on October 2, 2026[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e].

[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e]: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/reporting/2026-09-report.md
[^evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7]: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/architectures/single-agent-human-approval.md
