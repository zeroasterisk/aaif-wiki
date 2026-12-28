---
type: pattern
title: Human Approval Gate
description: Workflow governance pattern parking an agent run until an authorized
  human principal submits an explicit decision on an exact immutable proposal.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/patterns/human-approval-gate.md
tags:
- workflows
- governance
- patterns
- human-in-the-loop
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:19:42.581025+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-3e360b3d4277-1647d428
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/patterns/human-approval-gate.md
  author: Zayne Turner
  last_modified: '2026-08-05T23:05:12-04:00'
---

# Overview

The Human Approval Gate pattern resolves the governance challenge where an agent workflow encounters an action whose risk, regulatory audit obligations, or systemic ownership requires judgment from an accountable human before causing a protected effect.[^evt-wg-workflows-and-process-integration-file-3e360b3d4277-1647d428] The pattern ensures that the decision binds strictly to the exact proposal content reviewed by the human and maintains workflow safety while awaiting that determination.

This pattern is composed in workflows such as [Single-Agent Process with Human Approval](../architectures/single-agent-human-approval.md) and couples directly with the [Proposal/Execution Split](proposal-execution-split.md) and [Durable Wait](durable-wait.md) patterns.[^evt-wg-workflows-and-process-integration-file-3e360b3d4277-1647d428]

# Architecture / Specification

Human interaction surfaces operate at human timescales that exceed the lifetime of active presentation processes. In this pattern, the workflow engine parks execution via a durable wait upon presenting an immutable proposal to a uniquely identified, authorized human.[^evt-wg-workflows-and-process-integration-file-3e360b3d4277-1647d428]

```text
immutable proposal ──► present to authorized human ──► explicit decision
                              │                           │
                              └── durable wait ─────────┘
                                          │
                          decision record: who · what · when
```

Execution requires four underlying capabilities: an execution engine, a human interaction surface, a state/context store, and an immutable audit log.[^evt-wg-workflows-and-process-integration-file-3e360b3d4277-1647d428]

## Core Invariants

Any compliant implementation of the pattern must maintain the following operational invariants:[^evt-wg-workflows-and-process-integration-file-3e360b3d4277-1647d428]

1. **Authorized Individual Principal**: The approver must be a uniquely identified human principal authorized for the decision class; shared accounts or ambient role groups do not qualify.
2. **Immutable Proposal Binding**: The interaction surface must present the exact, immutable proposal version to which the subsequent decision will bind.
3. **Explicit Decision Requirement**: Approval and rejection must be explicit decisions. Silence, timeout, delivery failure, and system errors never denote implicit approval.
4. **Unified Decision Record**: The generated decision record must record the proposal version, approver identity, decision value, and timestamp under the same workflow run identity.
5. **Proposal Invalidation on Mutation**: Any modified or superseded proposal invalidates prior context and demands a fresh approval decision.
6. **Bounded Deadlines and Escalation**: Pending requests must enforce explicit expiration deadlines and documented escalation paths.
7. **Idempotent Resumption**: Duplicate, late, or out-of-order decision events cannot resume or trigger downstream execution more than once.

# Lifecycle History

Authored under the Reference Architectures workstream of the [Workflows & Process Integration Working Group](../working-groups/workflows-and-process-integration.md) as part of the job-oriented reference architecture framework.[^evt-wg-workflows-and-process-integration-file-3e360b3d4277-1647d428]

# References

- [Single-Agent Process with Human Approval](../architectures/single-agent-human-approval.md)
- [Proposal/Execution Split](proposal-execution-split.md)
- [Durable Wait](durable-wait.md)

[^evt-wg-workflows-and-process-integration-file-3e360b3d4277-1647d428]: Workflows & Process Integration WG, `workstreams/reference-architectures/patterns/human-approval-gate.md`.
