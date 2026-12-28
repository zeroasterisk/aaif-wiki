---
type: guideline
title: Working Group Reporting Template
description: Standardized document structure, metadata requirements, and review lifecycle
  governing monthly Working Group reports to the Technical Committee.
resource: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-monthly-report/template.md
tags:
- guideline
- governance
- reporting
- technical-committee
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:03:02.910098+00:00'
sources:
- id: evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2
  resource: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-monthly-report/template.md
  author: Alex Frazer
  last_modified: '2026-10-26T11:07:46-04:00'
---

# Overview

The Working Group Reporting Template defines the standardized format, pull request metadata conventions, and asynchronous review lifecycle required for monthly Working Group reports submitted to the [Technical Committee](../governance/technical-committee.md)[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2]. Reports ensure that milestone delivery, ecosystem engagements, operational blockers, and explicit governance requests are documented with scannable, durable evidence[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2].

# Architecture / Specification

## Submission Contract
Reports must strictly follow automated intake conventions[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2]:
- **File Location:** `reporting/YYYY-MM-report.md` (case-sensitive, e.g., `reporting/2026-06-report.md`).
- **Pull Request Title:** Exactly `[Report] YYYY-MM`.
- **Pull Request Label:** `monthly-report`.
- **Reviewers:** Designated Technical Committee GitHub team.
- **Timeline:** Due by the last business day of the reporting month; review window closes 7 calendar days after submission. Reports are merged upon sign-off or window closure[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2].

## Required Report Sections
Each report is organized under eight canonical sections[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2]:
1. **Header Metadata:** Working Group name, reporting period, chairs with affiliations, and submission date.
2. **Summary:** Two to three sentences summarizing the month at a glance.
3. **Progress Against Objectives:** Status of prior month focus items tied to charter deliverables and KPIs.
4. **Ecosystem Highlights:** Engagements with external standard bodies such as OWASP, AARM, or MCP.
5. **Blockers and Risks:** Operational dependencies, resource risks, or technical impediments.
6. **Decisions Needed from the TC:** Explicit, actionable decision requests with deadlines.
7. **Next Month's Focus:** Top two to three forward-looking priorities.
8. **Metrics / Links:** Verifiable links to merged pull requests, closed issues, meeting notes, and releases.

# References
- [AAIF WG Monthly Report](../skills/aaif-wg-monthly-report.md)
- [Technical Committee](../governance/technical-committee.md)

[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2]: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-monthly-report/template.md
