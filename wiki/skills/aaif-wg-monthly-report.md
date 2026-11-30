---
type: skill
title: AAIF Working Group Monthly Report Generator
description: Agent skill compiling evidence-based AAIF working group monthly reports
  to the Technical Committee from meeting notes, git telemetry, and prior records.
resource: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-monthly-report/SKILL.md
tags:
- aaif
- skills
- reporting
- technical-committee
- governance
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:25:31.663784+00:00'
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
The `aaif-wg-monthly-report` skill is an agent operational skill that assists working group chairs in drafting standardized, evidence-backed monthly reports for submission to the [Technical Committee](../governance/technical-committee.md)[^evt-working-group-chairs-file-b41d2241e043-0366462a]. The skill gathers meeting notes, Git repository activity, and preceding monthly deliverables to draft a concise report at `reporting/YYYY-MM-report.md`, ensuring charter progress, risks, and requested TC decisions are traceable to durable evidence[^evt-working-group-chairs-file-b41d2241e043-0366462a][^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2].

# Architecture / Specification
The skill operates in the target working group's repository checkout under a five-stage execution pipeline[^evt-working-group-chairs-file-b41d2241e043-0366462a]:

1. **Establish the Reporting Contract:** Resolves group identity, chair affiliations, and the reporting month. It consults local repo templates (`reporting/TEMPLATE.md`) or defaults to the standard template while enforcing TC monthly reporting guidelines for paths, review timelines, and PR conventions[^evt-working-group-chairs-file-b41d2241e043-0366462a][^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2].
2. **Build an Evidence Ledger:** Aggregates durable artifacts across the calendar month window:
   - Prior month report (`reporting/<previous YYYY-MM>-report.md`) focus items as baseline objectives.
   - Meeting notes capturing decisions, deliverables, blockers, and ecosystem developments.
   - GitHub CLI activity tracking merged PRs, open PRs, created/closed issues, and released tags via `gh pr list`, `gh issue list`, and `gh release list`[^evt-working-group-chairs-file-b41d2241e043-0366462a].
3. **Draft the Report:** Writes the report into the [Working Group Reporting Template](../guidelines/working-group-reporting-template.md) schema, capturing summary narrative, charter progress, ecosystem highlights, blockers/risks, explicit TC asks, and next month focus areas[^evt-working-group-chairs-file-b41d2241e043-0366462a][^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2].
4. **Validate Draft Integrity:** Checks that all claims reference durable evidence, dates match the reporting window, and TC decision requests are concrete and actionable[^evt-working-group-chairs-file-b41d2241e043-0366462a].
5. **Hand Off to Chair:** Provides the chair with a submission checklist requiring a pull request titled `[Report] <YYYY-MM>` bearing the `monthly-report` label and tagging the TC review team[^evt-working-group-chairs-file-b41d2241e043-0366462a][^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2].

# Lifecycle History
Authored as part of the `aaif/working-group-chairs` operational toolkit to enforce governance consistency, eliminate manual administrative overhead for working group chairs, and provide verifiable oversight reporting across AAIF projects[^evt-working-group-chairs-file-b41d2241e043-0366462a].

[^evt-working-group-chairs-file-b41d2241e043-0366462a]: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-monthly-report/SKILL.md
[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2]: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-monthly-report/template.md
