---
type: pattern
title: Human Approval Gate
description: Workflow governance pattern requiring an authorized human decision on
  an exact immutable proposal before side-effecting execution.
resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/66
tags:
- pattern
- governance
- approval
- identity
- workflows
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:17:25.084434+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-pr-66
  resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/66
  author: smcd
  last_modified: '2026-12-03T05:28:06+00:00'
---

# Overview

The human approval gate is a workflow governance pattern requiring an explicit decision from an authorized human operator before an agentic system can enact privileged side effects. The pattern couples an immutable proposal snapshot to an authenticated human decision record to ensure clear attribution and policy enforcement.

# Architecture / Specification

Execution halts at the gate until an authorized approver reviews the immutable payload. Under proposed identity and evidence invariants, the requirement that approvers be uniquely identified is scoped to the organization accountable for the decision[^evt-wg-workflows-and-process-integration-pr-66]. The decision record may contain a pseudonymous identifier that only the accountable organization can resolve, protecting operator privacy and preventing external evidence consumers from unnecessarily learning individual approver identities across organizational hand-offs[^evt-wg-workflows-and-process-integration-pr-66].

# Lifecycle History

Developed within the Workflows and Process Integration Working Group in coordination with identity and evidence requirements, the gate specification was refined in PR #66 to clarify pseudonymous identification boundaries for cross-organizational audit trails[^evt-wg-workflows-and-process-integration-pr-66].

[^evt-wg-workflows-and-process-integration-pr-66]: https://github.com/aaif/wg-workflows-and-process-integration/pull/66
