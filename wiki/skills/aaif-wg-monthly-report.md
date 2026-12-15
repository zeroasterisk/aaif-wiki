---
type: skill
title: AAIF Working Group Monthly Report
description: Procedural agent skill compiling monthly Technical Committee progress
  reports from meeting minutes, repo activity, and durable evidence.
resource: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-monthly-report/SKILL.md
tags:
- skill
- reporting
- governance
- technical-committee
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:48:08.010464+00:00'
sources:
- id: evt-working-group-chairs-file-b41d2241e043-0366462a
  resource: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-monthly-report/SKILL.md
  author: Alex Frazer
  last_modified: '2026-10-26T11:07:46-04:00'
- id: evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2
  resource: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-monthly-report/template.md
  author: Alex Frazer
  last_modified: '2026-10-26T11:07:46-04:00'
---

# Overview
`aaif-wg-monthly-report` is an automated procedural skill that drafts evidence-based monthly reports to the [Technical Committee](../governance/technical-committee.md) on behalf of AAIF working group chairs [^evt-working-group-chairs-file-b41d2241e043-0366462a]. Executed from a checkout of the target working group repository, the skill synthesizes the reporting month's meeting notes, GitHub repository activity, and the prior month's commitments into a standardized report at `reporting/YYYY-MM-report.md` [^evt-working-group-chairs-file-b41d2241e043-0366462a][^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2].

# Architecture / Specification
The skill operates as a multi-stage workflow with human-in-the-loop sign-off by working group chairs:
- **Inputs:** Captures working group name, chair names and affiliations, reporting month, GitHub repository slug, meeting notes paths, and the designated TC reviewer team handle [^evt-working-group-chairs-file-b41d2241e043-0366462a].
- **Reporting Contract:** Prioritizes local repository guidelines (`reporting/TEMPLATE.md`) for section content while enforcing TC-level overrides for file path naming (`reporting/YYYY-MM-report.md`), PR title conventions (`[Report] <YYYY-MM>`), PR label (`monthly-report`), and submission timing [^evt-working-group-chairs-file-b41d2241e043-0366462a][^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2].
- **Evidence Ledger:** Assembles durable evidence covering the exact calendar month using GitHub CLI queries (`gh pr list`, `gh issue list`, `gh release list`) and corroborated meeting records, mapping each candidate update to charter objectives, deliverables, or KPIs [^evt-working-group-chairs-file-b41d2241e043-0366462a].
- **Template Structure:** Emits standardized sections covering Summary, Progress Against Objectives, Ecosystem Highlights, Blockers and Risks, Decisions Needed from the TC, Next Month's Focus, and Metrics/Links [^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2].
- **Handoff and Review Cadence:** Reports are submitted by the last business day of the reporting month, opening a 7-calendar-day TC review window prior to merging [^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2].

[^evt-working-group-chairs-file-b41d2241e043-0366462a]: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-monthly-report/SKILL.md
[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2]: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-monthly-report/template.md
