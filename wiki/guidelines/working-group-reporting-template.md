---
type: guideline
title: Working Group Monthly Reporting Template
description: Standardized operational reporting schema, pull request conventions,
  review schedules, and section specifications for monthly AAIF Technical Committee
  reports.
resource: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-monthly-report/template.md
tags:
- aaif
- guidelines
- governance
- reporting
- technical-committee
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:25:31.663784+00:00'
sources:
- id: evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2
  resource: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-monthly-report/template.md
  author: Alex Frazer
  last_modified: '2026-10-26T11:07:46-04:00'
- id: evt-working-group-chairs-file-b41d2241e043-0366462a
  resource: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-monthly-report/SKILL.md
  author: Alex Frazer
  last_modified: '2026-10-26T11:07:46-04:00'
---

# Overview
The Working Group Monthly Reporting Template standardizes how AAIF Technical Working Groups report monthly progress, risks, and governance requests to the [Technical Committee](../governance/technical-committee.md)[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2]. Preserved under `reporting/TEMPLATE.md` and instantiated at `reporting/YYYY-MM-report.md`, the template ensures asynchronous, scannable oversight of charter deliverables across the foundation[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2][^evt-working-group-chairs-file-b41d2241e043-0366462a].

# Architecture / Specification
The reporting specification defines strict intake metadata, schedule constraints, and report sections[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2]:

## Operational Workflow & PR Conventions
- **File Location:** Copied to `reporting/YYYY-MM-report.md` (case-sensitive, e.g., `reporting/2026-06-report.md`)[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2].
- **PR Title Format:** Pull requests must be titled exactly `[Report] <YYYY-MM>` (e.g., `[Report] 2026-06`)[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2].
- **Labeling:** PRs must be tagged with the `monthly-report` label[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2].
- **Submission Timing & Review Window:** Reports are due by the last business day of the reporting month. The TC review window closes 7 calendar days after submission, after which the PR may be merged upon TC sign-off or window closure[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2].

## Report Sections
1. **Frontmatter Metadata:** Identifies working group name, reporting period, chair names and affiliations, and submission date[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2].
2. **Summary:** 2–3 sentences capturing the month at a glance[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2].
3. **Progress Against Objectives:** Evaluates prior month focus items and maps achievements to charter deliverables or milestones. Highlights any material change in scope, schedule, or ownership[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2].
4. **Ecosystem Highlights:** Summarizes cross-organizational engagements (e.g., OWASP, AARM, MCP ACS) or specifies "None this month"[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2].
5. **Blockers and Risks:** Documents operational dependencies, external risks, and blockers affecting deliverables[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2].
6. **Decisions Needed from the TC:** Explicit asks stating the required decision, proposed action, and response deadline to facilitate async review in the PR[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2].
7. **Next Month's Focus:** The top 2–3 priorities for the forthcoming month[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2].
8. **Metrics / Links:** Permalinks to merged PRs, closed issues, releases, and dashboards; unmeasured indicators must state "Not tracked" rather than estimated values[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2].

# Lifecycle History
Maintained under the `aaif/working-group-chairs` repository alongside automation tooling such as [aaif-wg-monthly-report](../skills/aaif-wg-monthly-report.md) to harmonize governance intake across AAIF working groups[^evt-working-group-chairs-file-b41d2241e043-0366462a][^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2].

[^evt-working-group-chairs-file-b41d2241e043-0366462a]: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-monthly-report/SKILL.md
[^evt-working-group-chairs-file-f863c50ea9a7-ebe3d9f2]: https://github.com/aaif/working-group-chairs/blob/64a22a2d76dbf349c074cbba3e22d4a509a85e6e/skills/aaif-wg-monthly-report/template.md
