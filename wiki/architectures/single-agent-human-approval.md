---
type: architecture
title: Single-Agent with Human Approval Reference Architecture
description: Job-oriented reference architecture enforcing an explicit split between
  probabilistic agent proposal generation and deterministic human review gates before
  side-effect execution.
resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/68
tags:
- architecture
- workflows
- human-in-the-loop
- approval-gates
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:19:09.584572+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-pr-68
  resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/68
  author: CasperGN
  last_modified: '2026-12-09T10:26:59+00:00'
---

# Overview
The Single-Agent with Human Approval Reference Architecture standardizes the boundary between an autonomous agent generating proposed operational actions and a human operator retaining authoritative execution approval [^evt-wg-workflows-and-process-integration-pr-68]. Designed for tasks carrying material risk or non-reversible side effects, this architecture ensures that probabilistic model reasoning cannot directly dispatch external system mutations without passing through an explicit review checkpoint [^evt-wg-workflows-and-process-integration-pr-68].

By formalizing the separation between proposal synthesis and tool invocation, the pattern enables predictable runtime governance while maintaining interactive workflow progression [^evt-wg-workflows-and-process-integration-pr-68]. It pairs closely with foundational workflow patterns including [proposal-execution-split](../patterns/proposal-execution-split.md) and [human-approval-gate](../patterns/human-approval-gate.md).

# Architecture / Specification
The architecture models the workflow across distinct lifecycle phases governed by deterministic validation gates:

1. **Activity Prerequisites and Context Ingestion**: Required operational activities, scope boundaries, and policy constraints are defined as structural prerequisites prior to agent invocation rather than evaluated as late-stage gates [^evt-wg-workflows-and-process-integration-pr-68].
2. **Proposal Synthesis**: The agent executes bounded reasoning and prepares an explicit action proposal detailing the planned tool calls, targets, and expected state changes [^evt-wg-workflows-and-process-integration-pr-68].
3. **Approval Checkpoint and Verification Checklist**: The workflow enters a suspended state where candidate outputs are measured against a standardized human approval checklist and evaluated via an explicit approval flowchart [^evt-wg-workflows-and-process-integration-pr-68].
4. **Authorized Execution**: Upon explicit human authorization, the runtime dispatches the validated payload to external tools; rejections trigger structured feedback loops or workflow termination [^evt-wg-workflows-and-process-integration-pr-68].

# Lifecycle History
- Initial drafting established the core separation of proposal and execution gates.
- Enhanced with standardized approval checklists, visual flowcharts, and prerequisite activity sequencing [^evt-wg-workflows-and-process-integration-pr-68].

# References
- [Proposal Execution Split Pattern](../patterns/proposal-execution-split.md)
- [Human Approval Gate Pattern](../patterns/human-approval-gate.md)
- [Approval Checkpoint Pattern](../patterns/approval-checkpoint.md)

[^evt-wg-workflows-and-process-integration-pr-68]: https://github.com/aaif/wg-workflows-and-process-integration/pull/68
