---
type: architecture
title: Single-Agent Human-Approval Reference Architecture
description: Reference architecture executing a human-approved operation where a single
  agent prepares a proposal and an authorized human explicitly validates it before
  side-effect execution.
resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/53
tags:
- architecture
- human-in-the-loop
- governance
- single-agent
- workflows
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:18:50.724015+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-pr-53
  resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/53
  author: zaynelt
  last_modified: '2026-10-09T18:55:43+00:00'
---

# Overview
The Single-Agent Human-Approval reference architecture defines an operational pattern where an autonomous agent formulates an action proposal requiring explicit authorization by a designated human before mutations or side effects can execute[^evt-wg-workflows-and-process-integration-pr-53]. By isolating the unverified generation of execution payloads from the authority required to execute them, the architecture prevents unauthorized actions while preserving agentic autonomy during preparation.

# Architecture / Specification
The reference architecture specifies distinct capability roles rather than prescribing physical deployment topologies[^evt-wg-workflows-and-process-integration-pr-53]:
- **Proposer Agent**: A single autonomous agent tasked with analyzing task context, gathering necessary data, and constructing a fully formed execution proposal[^evt-wg-workflows-and-process-integration-pr-53].
- **Approval Checkpoint**: A deterministic policy enforcement gate that suspends execution, surfaces proposal diffs or planned actions to a human operator, and waits for a signed or recorded authorization decision.
- **Human Approver**: An authorized principal who reviews the proposal against organizational policy and operational risks, granting or rejecting execution authority.
- **Executor**: An execution runtime that consumes the approved proposal and dispatches side effects to external systems or tool boundaries.

The architecture emphasizes separation of authority rather than strict physical process separation[^evt-wg-workflows-and-process-integration-pr-53]. Side effects subject to approval are non-exhaustive and include irreversible data writes, privileged external API calls, financial commitments, and high-impact infrastructure state changes[^evt-wg-workflows-and-process-integration-pr-53].

# Lifecycle History
Authored by the Workflows and Process Integration Working Group as a foundational reference pattern. PR #53 refined the architecture's framing following Technical Committee feedback, clarifying that capability roles define architectural boundaries regardless of deployment topology, expanding side-effect examples, and scoping the candidate checklist to single-agent proposal generation[^evt-wg-workflows-and-process-integration-pr-53].

# References
- [Patterns: Proposal-Execution Split](../patterns/proposal-execution-split.md)
- [Patterns: Human-Approval Gate](../patterns/human-approval-gate.md)
- [Patterns: Approval Checkpoint](../patterns/approval-checkpoint.md)

[^evt-wg-workflows-and-process-integration-pr-53]: https://github.com/aaif/wg-workflows-and-process-integration/pull/53
