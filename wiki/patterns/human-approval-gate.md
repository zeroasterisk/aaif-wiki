---
type: pattern
title: Human Approval Gate Pattern
description: Workflow governance pattern requiring authorized sign-off on staged agent
  actions with accountable pseudonymous approver resolution.
resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/66
tags:
- governance
- patterns
- workflows
- approvals
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:46:43.453972+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-pr-66
  resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/66
  author: smcd
  last_modified: '2026-12-03T05:28:06+00:00'
---

# Overview

The Human Approval Gate pattern pauses automated execution at sensitive transition boundaries, requiring explicit review and sign-off by an authorized human approver before agent actions can execute [^evt-wg-workflows-and-process-integration-pr-66].

To reconcile governance verification with privacy and cross-organizational data protection, an approver's "unique identification" is defined relative to the organization accountable for the decision [^evt-wg-workflows-and-process-integration-pr-66]. Execution records may store a pseudonymous approver identifier resolvable exclusively by the accountable organization, ensuring cross-boundary auditability without unnecessarily disclosing personal identities to external readers [^evt-wg-workflows-and-process-integration-pr-66].

# Architecture / Specification

The approval gate pattern enforces operational invariants across review lifecycles:

- **Staged Action Manifest**: Agent intent is staged in an immutable, inspectable format exposing proposed side effects and parameters.
- **Accountable Approver Resolution**: Sign-offs require an approver uniquely identified within the accountable entity's authority domain [^evt-wg-workflows-and-process-integration-pr-66]. Pseudonymous credentials may be attached to public or downstream records to protect approver identity while preserving internal auditability [^evt-wg-workflows-and-process-integration-pr-66].
- **Cryptographic Binding**: Approvals cryptographically bind the authorizing party's sign-off to the exact hash of the staged payload.

# Lifecycle History

Curated within the Workflows and Process Integration Working Group, PR #66 refined the unique approver identification invariant to clarify that pseudonymity is permitted across inter-organizational boundaries provided the accountable organization maintains deterministic resolution [^evt-wg-workflows-and-process-integration-pr-66].

# References

- [../patterns/proposal-execution-split.md](../patterns/proposal-execution-split.md)
- [../patterns/approval-checkpoint.md](../patterns/approval-checkpoint.md)
- [../working-groups/workflows-and-process-integration.md](../working-groups/workflows-and-process-integration.md)

[^evt-wg-workflows-and-process-integration-pr-66]: https://github.com/aaif/wg-workflows-and-process-integration/pull/66
