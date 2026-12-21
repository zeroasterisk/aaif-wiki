---
type: architecture
title: Single-Agent Process with Human Approval
description: Job-oriented reference architecture enforcing a structural split between
  probabilistic agent proposal generation, human authorization, and deterministic
  execution of protected effects.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/architectures/single-agent-human-approval.md
tags:
- architecture
- reference-architecture
- human-in-the-loop
- governance
- durable-execution
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:07:13.030466+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/architectures/single-agent-human-approval.md
  author: Zayne Turner
  last_modified: '2026-11-05T08:39:07-08:00'
---

# Overview

The Single-Agent Process with Human Approval reference architecture provides a structural pattern for enterprise operations where an autonomous agent prepares an action, an authorized human approves or rejects it, and a workflow-controlled executor completes the protected effect[^evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7]. It is specifically designed for scenarios where an agent's output produces irreversible, costly, or compliance-governed mutations in external systems, such as processing refunds, issuing configuration changes, or sending external communications[^evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7].

By enforcing an authority boundary rather than relying on prompt-level self-restraint, the architecture guarantees that the agent lacks direct capability or credentials to trigger protected actions[^evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7]. Instead, a deterministic, workflow-managed executor performs the approved payload verbatim after validating an explicit approval record[^evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7].

# Architecture / Specification

### Composed Patterns
This reference architecture is assembled from three foundational workflow patterns:
- [Proposal/Execution Split](../patterns/proposal-execution-split.md): Separates the probabilistic generation of proposed operations from their deterministic execution[^evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7].
- [Human Approval Gate](../patterns/human-approval-gate.md): Mandates explicit, recorded human consent on the immutable proposal before execution can proceed[^evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7].
- [Durable Wait](../patterns/durable-wait.md): Converts waiting periods into persisted state records so that multi-day approval latencies, restarts, or engine crashes preserve the pending task without lost context or duplicated execution[^evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7].

### Required Capabilities
The architecture requires seven distinct functional roles[^evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7]:
1. **Execution Engine:** Coordinates activity transitions and maintains execution durability.
2. **Agent:** Gathers context, performs reasoning, and crafts structured proposal payloads.
3. **Tool Access Layer:** Exposes read-only or low-risk operational tools to the agent while gating write capabilities.
4. **State / Context Store:** Persists checkpoint data, run history, and immutable payloads.
5. **Human Interaction Surface:** Presents exact proposal details to designated approvers and captures sign-off or rejection.
6. **Workflow-Controlled Executor:** Holds privileged credentials to trigger protected effects only upon receiving authenticated approval.
7. **Audit Log:** Captures the complete intent-decision-effect chain (proposer, approver, executor).

### Invariants and Guarantees
1. **No Protected Effect Without Human Approval:** The capability and credentials required to invoke the external side effect are inaccessible to the agent[^evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7]. What executes is strictly identical to the approved proposal.
2. **Durability Across Asynchronous Pauses:** Runs survive process death, node rebalancing, or redeployments during prolonged human review intervals[^evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7].
3. **Deterministic Terminal State:** Every execution completes in a known state with full cryptographic and operational traceability in the system of record[^evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7].

# Lifecycle History
Maintained under the [Workflows and Process Integration Working Group](../working-groups/workflows-and-process-integration.md) as part of the core reference architecture workstream[^evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7].

[^evt-wg-workflows-and-process-integration-file-a4fea1b2d544-2fb150b7]: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/architectures/single-agent-human-approval.md
