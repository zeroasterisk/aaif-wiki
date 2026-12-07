---
type: policy
title: Project Lifecycle Policy
description: Technical governance policy defining AAIF project lifecycle stages, submission
  requirements, progression criteria, and annual review procedures.
resource: https://github.com/aaif/technical-committee/blob/684c3d2a07da3a8d55f87647bc125b2fcd5631be/governance/project-lifecycle-policy.md
tags:
- governance
- projects
- lifecycle
- technical-committee
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:23:31.352803+00:00'
sources:
- id: evt-technical-committee-file-8f732085cd4f-04c1d0b2
  resource: https://github.com/aaif/technical-committee/blob/684c3d2a07da3a8d55f87647bc125b2fcd5631be/governance/project-lifecycle-policy.md
  author: Manik Surtani
  last_modified: '2026-10-15T16:14:10+11:00'
- id: evt-project-proposals-file-6c7de919a622-15a00e3a
  resource: https://github.com/aaif/project-proposals/blob/24210e3c136914c2df3bd643c1c717eabcb33ff5/.github/ISSUE_TEMPLATE/project-proposal.yml
  author: Manik Surtani
  last_modified: '2026-10-15T16:13:53+11:00'
---

# Overview
The Project Lifecycle Policy serves as the governing technical policy for admitting, categorizing, and graduating open-source software projects within the Agentic AI Foundation (AAIF)[^evt-technical-committee-file-8f732085cd4f-04c1d0b2]. It defines four distinct lifecycle stages—Sandbox, Growth, Impact, and Emeritus—matching Foundation mentorship, operational infrastructure, and governance oversight to project maturity[^evt-technical-committee-file-8f732085cd4f-04c1d0b2].

All prospective projects enter the Foundation via the [Project Proposal Process](../policies/project-proposal-process.md) using the centralized project proposals tracker, requiring permissive open licensing and transparent public governance[^evt-technical-committee-file-8f732085cd4f-04c1d0b2][^evt-project-proposals-file-6c7de919a622-15a00e3a]. Progression across stages is evaluated periodically to reflect multi-organization adoption and operational sustainability[^evt-technical-committee-file-8f732085cd4f-04c1d0b2].

# Architecture / Specification
## Lifecycle Stages
- **Sandbox Stage**: Entry-level stage intended for nascent projects, experimental standards implementations, or exploratory technologies seeking foundation alignment, initial community contribution, and collaborative development[^evt-technical-committee-file-8f732085cd4f-04c1d0b2].
- **Growth Stage**: Intermediate stage for projects demonstrating active multi-organizational adoption, documented release cadences, structured governance practices, and a growing contributor base[^evt-technical-committee-file-8f732085cd4f-04c1d0b2].
- **Impact Stage**: Flagship tier reserved for mature, mission-critical technologies with broad industry deployment, high security hygiene, automated release mechanisms, and resilient, independent maintainer communities[^evt-technical-committee-file-8f732085cd4f-04c1d0b2].
- **Emeritus Stage**: End-of-life status for projects that have achieved their goals, merged into successor architectures, or ceased active community maintenance[^evt-technical-committee-file-8f732085cd4f-04c1d0b2].

## Mandatory Submission Requirements
Proposals submitted to the Foundation must provide comprehensive technical disclosures[^evt-technical-committee-file-8f732085cd4f-04c1d0b2][^evt-project-proposals-file-6c7de919a622-15a00e3a]:
- Project identity, mission alignment, origin history, and relationship to existing AAIF technical initiatives[^evt-technical-committee-file-8f732085cd4f-04c1d0b2].
- Release under an OSI-approved permissive open-source license[^evt-technical-committee-file-8f732085cd4f-04c1d0b2].
- Public repository location, publicly accessible issue tracker, and documented contribution processes[^evt-technical-committee-file-8f732085cd4f-04c1d0b2].
- Publicly visible automated validation, release methodology, and dependency licensing inventories[^evt-technical-committee-file-8f732085cd4f-04c1d0b2].
- Core maintainer identification, documented governance models (`GOVERNANCE.md`), official communication forums, and existing financial sponsorship or infrastructure requests[^evt-technical-committee-file-8f732085cd4f-04c1d0b2].

## Annual Review Governance
The [Technical Committee](../governance/technical-committee.md) conducts an annual review of all hosted projects to assess ongoing health, verify open governance compliance, review graduation requests, and transition inactive projects into the Emeritus stage[^evt-technical-committee-file-8f732085cd4f-04c1d0b2].

# Lifecycle History
First established on March 18, 2026, the policy was updated on October 15, 2026, formalizing criteria for stage progression, review cadences, and integration with the automated proposal workflow[^evt-technical-committee-file-8f732085cd4f-04c1d0b2].

# References
- AAIF Project Lifecycle Policy (Updated 2026-10-15)[^evt-technical-committee-file-8f732085cd4f-04c1d0b2]
- [Project Proposal Process](../policies/project-proposal-process.md)
- [Technical Committee](../governance/technical-committee.md)

[^evt-project-proposals-file-6c7de919a622-15a00e3a]: https://github.com/aaif/project-proposals/blob/24210e3c136914c2df3bd643c1c717eabcb33ff5/.github/ISSUE_TEMPLATE/project-proposal.yml
[^evt-technical-committee-file-8f732085cd4f-04c1d0b2]: https://github.com/aaif/technical-committee/blob/684c3d2a07da3a8d55f87647bc125b2fcd5631be/governance/project-lifecycle-policy.md
