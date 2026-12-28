---
type: skill
title: AAIF WG Monthly Report
description: Procedural agent skill compiling evidence-based monthly Technical Committee
  progress reports from meeting notes, pull requests, and git milestones.
resource: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-monthly-report/SKILL.md
tags:
- skill
- governance
- reporting
- automation
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:03:02.910098+00:00'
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

The AAIF Working Group Monthly Report skill is an operational agent skill designed for working group chairs to draft structured, evidence-based monthly reports to the [Technical Committee](../governance/technical-committee.md)[^evt-working-group-chairs-file-b41d2241e043-0366462a]. It inspects repository meeting notes, previous reporting deliverables, and GitHub activity to make charter progress, variance, risks, and requested decisions fully auditable before submitting a pull request[^evt-working-group-chairs-file-b41d2241e043-0366462a].

# Architecture / Specification

## Input Parameters
The skill ingests the following parameters before drafting[^evt-working-group-chairs-file-b41d2241e043-0366462a]:
- Working group display name (e.g., "Security & Privacy").
- Chair names and corporate affiliations.
- Reporting month (calendar month window from first to last day).
- GitHub repository context (resolved via `gh repo view`).
- Meeting notes for the target period.
- GitHub handle of the Technical Committee reviewer team.

## Operational Workflow
The drafting pipeline executes across five distinct stages[^evt-working-group-chairs-file-b41d2241e043-0366462a]:
1. **Establish Reporting Contract:** Reads the current Technical Committee monthly reporting guideline and repo-local `reporting/TEMPLATE.md`[^evt-working-group-chairs-file-b41d2241e043-0366462a].
2. **Build Evidence Ledger:** Evaluates the previous month's report focus items, extracts corroborating meeting decisions, and queries GitHub via the `gh` CLI for merged PRs, open PRs, created/closed issues, and releases during the calendar window[^evt-working-group-chairs-file-b41d2241e043-0366462a].
3. **Draft Report:** Populates `reporting/YYYY-MM-report.md` conforming to [Working Group Reporting Template](../guidelines/working-group-reporting-template.md)[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2].
4. **Validate:** Ensures every reported outcome links to a durable URL or path, and validates absence of estimated or untracked metrics[^evt-working-group-chairs-file-b41d2241e043-0366462a].
5. **Hand Off:** Formulates PR title as `[Report] YYYY-MM`, assigns the `monthly-report` label, and requests TC review[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2].

# References
- [Working Group Reporting Template](../guidelines/working-group-reporting-template.md)
- [Technical Committee](../governance/technical-committee.md)

[^evt-working-group-chairs-file-b41d2241e043-0366462a]: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-monthly-report/SKILL.md
[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2]: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-monthly-report/template.md
