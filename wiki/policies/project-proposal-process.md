---
type: policy
title: Project Proposal Process
description: Operating procedure defining the intake workflow, automated compliance
  screening, engagement bar review, and dual-gate voting for hosting projects in the
  AAIF.
resource: https://github.com/aaif/technical-committee/blob/684c3d2a07da3a8d55f87647bc125b2fcd5631be/project_proposal_process.md
tags:
- governance
- projects
- intake
- process
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:59:33.985939+00:00'
sources:
- id: evt-technical-committee-file-05a7e66403db-9c234333
  resource: https://github.com/aaif/technical-committee/blob/684c3d2a07da3a8d55f87647bc125b2fcd5631be/project_proposal_process.md
  author: Manik Surtani
  last_modified: '2026-10-15T16:14:10+11:00'
- id: evt-project-proposals-file-b33563055168-3d9290b7
  resource: https://github.com/aaif/project-proposals/blob/24210e3c136914c2df3bd643c1c717eabcb33ff5/README.md
  author: Manik Surtani
  last_modified: '2026-10-15T16:13:53+11:00'
- id: evt-project-proposals-file-8f732085cd4f-ef6fdf4e
  resource: https://github.com/aaif/project-proposals/blob/24210e3c136914c2df3bd643c1c717eabcb33ff5/governance/project-lifecycle-policy.md
  author: Manik Surtani
  last_modified: '2026-10-15T16:13:53+11:00'
---

# Overview
The AAIF Project Proposal Process is the operating procedure governing how open-source software projects apply for, undergo review, achieve approval, and onboard into the Agentic AI Foundation.[^evt-technical-committee-file-05a7e66403db-9c234333] Codified in version v0.3 (effective August 28, 2026), this procedure implements the admission requirements of the [Project Lifecycle Policy](project-lifecycle-policy.md) through public proposal tracking in the `aaif/project-proposals` repository.[^evt-technical-committee-file-05a7e66403db-9c234333][^evt-project-proposals-file-b33563055168-3d9290b7]

# Architecture / Specification
## Six-Step Workflow
The review pipeline comprises six sequential stages, alongside parallel legal documentation preparation:[^evt-technical-committee-file-05a7e66403db-9c234333]
1. **Initial Intake**: The CTO and an automated intake agent screen submissions for completeness, execute technical compliance checks, and notify [Technical Committee](../governance/technical-committee.md) chairs via email and Discord.
2. **TC Q&A Window**: An asynchronous inquiry window conducted directly on the GitHub issue. Project submitters address TC questions and deliver an optional live presentation if requested by a TC member.
3. **Parallel Contributor Paperwork**: In parallel with Step 2, the submitter coordinates with LF PMO and LF Legal to draft contribution agreements, technical charters, and trademark transfers prior to Governing Board review.
4. **TC Vote**: The Technical Committee casts an offline vote on admission and recommends an initial lifecycle stage via LFX Vote.
5. **Governing Board Vote**: The Governing Board evaluates organizational readiness and resource allocation, casting an offline admission vote via LFX Vote.
6. **LF Legal Formation**: LF Legal and AAIF staff issue and execute final legal instruments via DocuSign.
7. **Technical Onboarding**: The submitter and LF IT transition repository ownership and integrate project infrastructure into foundation systems.

## Core Governance Principles
- **Engagement Bar**: To prevent rubber-stamping, submissions must meet a minimum engagement bar of active TC participation during Step 2 before advancing to a vote.[^evt-technical-committee-file-05a7e66403db-9c234333] If engagement falls short, chairs seek an on-demand TC supporter; if no member volunteers, the submission is rejected.
- **Offline Default and Automation**: The process defaults to asynchronous, offline execution (GitHub issues and LFX voting) across distributed time zones, directing owners to automate verification wherever possible.[^evt-technical-committee-file-05a7e66403db-9c234333]
- **Membership Decoupling**: Contributing organizations are not required to hold paid AAIF corporate membership, nor does project acceptance confer commercial membership tiers or Governing Board seats.[^evt-project-proposals-file-b33563055168-3d9290b7]

## Status Labels
Applications tracked on the Project Proposals Board utilize standardized lifecycle status labels:[^evt-project-proposals-file-b33563055168-3d9290b7]
- `New`: The application has entered the intake backlog.
- `Waiting on Comment`: Reviewers have requested clarifications or supplementary data.
- `Approved`: Accepted into the foundation project structure.
- `Declined`: Rejected, with rationale documented on the issue.
- `Too Early`: Determined unready for hosting; guidance provided for reapplication.

# References
- AAIF Project Proposals Repository: https://github.com/aaif/project-proposals [^evt-project-proposals-file-b33563055168-3d9290b7]
- Operating Procedure: https://github.com/aaif/technical-committee/blob/main/project_proposal_process.md [^evt-technical-committee-file-05a7e66403db-9c234333]

[^evt-project-proposals-file-b33563055168-3d9290b7]: https://github.com/aaif/project-proposals/blob/24210e3c136914c2df3bd643c1c717eabcb33ff5/README.md
[^evt-technical-committee-file-05a7e66403db-9c234333]: https://github.com/aaif/technical-committee/blob/684c3d2a07da3a8d55f87647bc125b2fcd5631be/project_proposal_process.md
