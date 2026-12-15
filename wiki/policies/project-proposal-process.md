---
type: policy
title: Project Proposal Process
description: Operating procedure defining the six-step intake, review, voting, and
  technical onboarding workflow for projects seeking hosting under the Agentic AI
  Foundation.
resource: https://github.com/aaif/project-proposals/blob/24210e3c136914c2df3bd643c1c717eabcb33ff5/governance/project-lifecycle-policy.md
tags:
- governance
- projects
- onboarding
- lifecycle
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:45:18.901086+00:00'
sources:
- id: evt-project-proposals-file-8f732085cd4f-ef6fdf4e
  resource: https://github.com/aaif/project-proposals/blob/24210e3c136914c2df3bd643c1c717eabcb33ff5/governance/project-lifecycle-policy.md
  author: Manik Surtani
  last_modified: '2026-10-15T16:13:53+11:00'
- id: evt-project-proposals-file-b33563055168-3d9290b7
  resource: https://github.com/aaif/project-proposals/blob/24210e3c136914c2df3bd643c1c717eabcb33ff5/README.md
  author: Manik Surtani
  last_modified: '2026-10-15T16:13:53+11:00'
- id: evt-technical-committee-file-05a7e66403db-9c234333
  resource: https://github.com/aaif/technical-committee/blob/684c3d2a07da3a8d55f87647bc125b2fcd5631be/project_proposal_process.md
  author: Manik Surtani
  last_modified: '2026-10-15T16:14:10+11:00'
---

# Overview
The Agentic AI Foundation (AAIF) Project Proposal Process defines the operating workflow through which open-source projects apply for, undergo review, receive governance approvals, and complete technical onboarding into the Foundation [^evt-technical-committee-file-05a7e66403db-9c234333]. While the [Project Lifecycle Policy](project-lifecycle-policy.md) provides the governing authority for lifecycle stages and progression criteria, this operational procedure executes the intake workflow [^evt-technical-committee-file-05a7e66403db-9c234333].

Submissions are submitted and tracked publicly as GitHub issues within the `aaif/project-proposals` repository and visualized on the Project Proposals Board [^evt-project-proposals-file-b33563055168-3d9290b7]. Foundation hosting does not require a project to originate from a member organization, nor does project acceptance confer Foundation membership or a Governing Board seat [^evt-project-proposals-file-b33563055168-3d9290b7].

# Architecture / Specification
## Operating Workflow
The process incorporates six sequential steps, alongside parallel legal preparation and an optional on-demand presentation [^evt-technical-committee-file-05a7e66403db-9c234333]:

1. **Initial Intake**: The Foundation CTO, assisted by an automated intake agent, performs completeness checks and technical smoke tests, gathering preliminary feedback from [Technical Committee Chairs](../governance/technical-committee.md) [^evt-technical-committee-file-05a7e66403db-9c234333].
2. **TC Q&A Window**: An asynchronous inquiry period conducted on the GitHub issue. To advance, proposals must satisfy a mandatory engagement bar requiring participation from a minimum threshold of Technical Committee members [^evt-technical-committee-file-05a7e66403db-9c234333]. If the bar is unmet, chairs seek an on-demand TC supporter; failing that, the submission is declined [^evt-technical-committee-file-05a7e66403db-9c234333]. Live presentations are scheduled only upon explicit TC member request [^evt-technical-committee-file-05a7e66403db-9c234333].
3. **Contributor Paperwork (Parallel Track)**: Technical charters, contributor agreements, and trademark transfers are prepared in parallel by Linux Foundation PMO and Legal counsel, ensuring execution readiness before Governing Board review [^evt-technical-committee-file-05a7e66403db-9c234333].
4. **Technical Committee Vote**: The Technical Committee votes asynchronously via LFX Vote on project mission alignment, technical merit, and designated lifecycle stage [^evt-technical-committee-file-05a7e66403db-9c234333].
5. **Governing Board Vote**: The AAIF Governing Board votes via LFX Vote to verify organizational readiness, legal standing, and resource commitments [^evt-technical-committee-file-05a7e66403db-9c234333].
6. **Legal Formation and Technical Onboarding**: Linux Foundation Legal finalizes agreements via DocuSign, after which Linux Foundation IT executes repository transfer and infrastructure integration [^evt-technical-committee-file-05a7e66403db-9c234333].

## Status Labels
Issue tracking utilizes standardized labels [^evt-project-proposals-file-b33563055168-3d9290b7]:
- `New`: Newly submitted application logged in the intake backlog.
- `Approved`: Application accepted into the AAIF project framework.
- `Declined`: Application declined with rationale recorded in issue comments.
- `Waiting on Comment`: Review paused pending applicant responses to reviewers.
- `Too Early`: Project not yet mature enough for admission; feedback provided for future reapplication.

# Lifecycle History
Operating procedure version v0.3 took effect on August 28, 2026, transitioning project evaluation to default offline execution and replacing single-champion requirements with a mandatory committee engagement bar [^evt-technical-committee-file-05a7e66403db-9c234333].

[^evt-project-proposals-file-b33563055168-3d9290b7]: https://github.com/aaif/project-proposals/blob/24210e3c136914c2df3bd643c1c717eabcb33ff5/README.md
[^evt-technical-committee-file-05a7e66403db-9c234333]: https://github.com/aaif/technical-committee/blob/684c3d2a07da3a8d55f87647bc125b2fcd5631be/project_proposal_process.md
