---
type: architecture
title: Single-Agent Human Approval Workflow
description: Job-oriented reference architecture enforcing a structural split between
  probabilistic agent proposal generation and deterministic, engine-managed execution
  and audit logging.
resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/70
tags:
- architecture
- workflows
- governance
- human-in-the-loop
- audit
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T08:05:12.735234+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-pr-70
  resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/70
  author: CasperGN
  last_modified: '2026-12-09T11:34:18+00:00'
---

# Overview
The Single-Agent Human Approval Workflow is a reference architecture that enforces an explicit structural separation between probabilistic agent reasoning and deterministic state execution [^evt-wg-workflows-and-process-integration-pr-70]. An autonomous agent produces proposed actions, but runtime state transitions, human approval gates, and compliance audit logging are strictly isolated within the deterministic execution engine [^evt-wg-workflows-and-process-integration-pr-70].

# Architecture / Specification
The reference architecture mandates strict operational boundaries:
- **Proposal Generation**: The agent operates within a bounded context to formulate candidate actions or plans without holding direct execution authority [^evt-wg-workflows-and-process-integration-pr-70].
- **Approval Checkpoint**: Proposed actions must route through a verifiable gate (such as [approval-checkpoint](../patterns/approval-checkpoint.md) or [human-approval-gate](../patterns/human-approval-gate.md)) prior to mutation [^evt-wg-workflows-and-process-integration-pr-70].
- **External Audit Boundary**: Audit logging and execution recording occur strictly outside the agent boundary [^evt-wg-workflows-and-process-integration-pr-70]. The deterministic execution engine captures verified state transitions, inputs, and authorization outcomes directly to prevent probabilistic agents from tampering with or omitting audit records [^evt-wg-workflows-and-process-integration-pr-70].

# Lifecycle History
Authored under the [Workflows and Process Integration Working Group](../working-groups/workflows-and-process-integration.md), this reference architecture implements the [proposal-execution-split](../patterns/proposal-execution-split.md) pattern. Proposed structural updates in PR #70 refined the state transition diagram to ensure audit output is emitted strictly by the execution engine rather than the agent harness [^evt-wg-workflows-and-process-integration-pr-70].

[^evt-wg-workflows-and-process-integration-pr-70]: https://github.com/aaif/wg-workflows-and-process-integration/pull/70
