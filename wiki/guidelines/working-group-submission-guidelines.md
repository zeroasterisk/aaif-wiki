---
type: guideline
title: Working Group Submission Guidelines
description: Operational intake workflows, eligibility criteria, and review stages
  governing the submission and approval of new or revived AAIF working groups.
resource: https://github.com/aaif/working-group-proposals/blob/1054856f6e1307fdfb56d51abcf9a87055ee0140/.github/ISSUE_TEMPLATE/working-group-proposal.yml
tags:
- governance
- working-groups
- proposals
- technical-committee
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:24:19.980709+00:00'
sources:
- id: evt-working-group-proposals-file-87b3376703c5-313cc435
  resource: https://github.com/aaif/working-group-proposals/blob/1054856f6e1307fdfb56d51abcf9a87055ee0140/.github/ISSUE_TEMPLATE/working-group-proposal.yml
  author: Manik Surtani
  last_modified: '2026-10-15T16:14:24+11:00'
- id: evt-working-group-proposals-file-b33563055168-6c29ea3b
  resource: https://github.com/aaif/working-group-proposals/blob/1054856f6e1307fdfb56d51abcf9a87055ee0140/README.md
  author: Manik Surtani
  last_modified: '2026-10-15T16:14:24+11:00'
---

# Overview
The AAIF Working Group Submission Guidelines establish the standardized intake, documentation, and review procedures for proposing new technical working groups or reviving concluded working groups under the Agentic AI Foundation[^evt-working-group-proposals-file-b33563055168-6c29ea3b]. Working groups serve as core technical bodies addressing distinct operational challenges across the agentic systems lifecycle[^evt-working-group-proposals-file-87b3376703c5-313cc435].

All working group proposals are managed asynchronously through the central `aaif/working-group-proposals` repository and tracked via the public Working Group Proposals Project Board[^evt-working-group-proposals-file-b33563055168-6c29ea3b]. While participation in working groups is open to all community members, proposal submissions must originate from a representative of an AAIF member organization, and working group chairs must represent Platinum, Gold, or Silver member organizations[^evt-working-group-proposals-file-87b3376703c5-313cc435].

# Architecture / Specification
## Application and Review Lifecycle
1. **Form Submission**: Submissions are filed via the standardized GitHub issue form in `aaif/working-group-proposals`[^evt-working-group-proposals-file-b33563055168-6c29ea3b]. Proposers seeking to revive a concluded working group must link to the prior repository, provide the previous charter, and specify what operational or technical conditions have changed[^evt-working-group-proposals-file-87b3376703c5-313cc435].
2. **Completeness Triage**: AAIF staff verify that required submitter details, organizational affiliations, and charter proposals meet baseline requirements before queuing on the tracking board[^evt-working-group-proposals-file-b33563055168-6c29ea3b].
3. **Asynchronous Technical Committee Review**: The [Technical Committee](../governance/technical-committee.md) reviews and comments on the submission thread[^evt-working-group-proposals-file-b33563055168-6c29ea3b].
4. **Dual-Governance Approval**: Establishing a working group requires formal approval from both the Technical Committee and the Governing Board[^evt-working-group-proposals-file-b33563055168-6c29ea3b]. Upon dual approval, the initiative enters the Sandbox stage under the [Working Group Lifecycle Policy](../policies/working-group-lifecycle-policy.md) to draft its operational charter; promotion to Active stage requires separate Technical Committee charter approval[^evt-working-group-proposals-file-87b3376703c5-313cc435].

## Status Taxonomy
Submissions on the tracking board use explicit status labels to signal review state[^evt-working-group-proposals-file-b33563055168-6c29ea3b]:
- `New`: The proposal is unreviewed and placed in the triage backlog.
- `Approved`: The proposal has received Technical Committee and Governing Board approval; the working group starts in Sandbox.
- `Declined`: The proposal has been declined, with documented rationale in the issue comments.
- `Waiting on Comment`: Reviewers have posted inquiries requiring additional evidence or clarifications from the submitters.
- `Too Early`: The proposal lacks prerequisites or operational maturity; feedback is provided for refinement or reapplication.

# References
- [Working Group Lifecycle Policy](../policies/working-group-lifecycle-policy.md)
- [Working Group Monthly Reporting Template](../guidelines/working-group-reporting-template.md)
- [Technical Committee](../governance/technical-committee.md)

[^evt-working-group-proposals-file-87b3376703c5-313cc435]: https://github.com/aaif/working-group-proposals/blob/1054856f6e1307fdfb56d51abcf9a87055ee0140/.github/ISSUE_TEMPLATE/working-group-proposal.yml
[^evt-working-group-proposals-file-b33563055168-6c29ea3b]: https://github.com/aaif/working-group-proposals/blob/1054856f6e1307fdfb56d51abcf9a87055ee0140/README.md
