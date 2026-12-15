---
type: guideline
title: Working Group Reporting Template
description: Standardized monthly reporting schema, PR submission workflow, and Technical
  Committee review cycle governing AAIF working groups and workstreams.
resource: https://github.com/aaif/wg-governance-risk-and-regulatory/blob/bfcefbf1250c2d3d6b6f2dcf20829a7ab24136a2/reporting/TEMPLATE.md
tags:
- governance
- reporting
- working-groups
- technical-committee
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T06:47:23.815853+00:00'
sources:
- id: evt-wg-governance-risk-and-regulatory-file-9677055e316b-05c3ca6e
  resource: https://github.com/aaif/wg-governance-risk-and-regulatory/blob/bfcefbf1250c2d3d6b6f2dcf20829a7ab24136a2/reporting/TEMPLATE.md
  author: Christina Harter
  last_modified: '2026-06-16T10:11:47-07:00'
- id: evt-wg-governance-risk-and-regulatory-pr-4
  resource: https://github.com/aaif/wg-governance-risk-and-regulatory/pull/4
  author: christinaharter
  last_modified: '2026-06-16T17:12:12+00:00'
- id: evt-wg-observability-and-traceability-file-9677055e316b-93d6f75a
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/reporting/TEMPLATE.md
  author: Christina Harter
  last_modified: '2026-06-16T10:16:08-07:00'
- id: evt-ws-taxonomy-landscape-file-9677055e316b-9ddc8f32
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/6ac90f517a064054d4113b3331c8c06e380258b8/reporting/TEMPLATE.md
  author: Christina Harter
  last_modified: '2026-06-16T10:17:42-07:00'
---

# Overview
The Working Group Reporting Template standardizes monthly progress disclosures, blocker escalations, and governance requests submitted by AAIF working groups and workstreams to the Technical Committee.[^evt-wg-governance-risk-and-regulatory-file-9677055e316b-05c3ca6e] It establishes a uniform reporting format across Foundation bodies, ensuring asynchronous oversight and predictable decision cycles.[^evt-wg-observability-and-traceability-file-9677055e316b-93d6f75a][^evt-ws-taxonomy-landscape-file-9677055e316b-9ddc8f32]

# Architecture / Specification
Working groups and workstreams instantiate the template at `reporting/YYYY-MM-report.md` within their respective repositories.[^evt-wg-governance-risk-and-regulatory-file-9677055e316b-05c3ca6e]

## Submission and Review Workflow
- **PR Naming Convention**: Pull requests must be titled `[Report] <WG name> – <Month YYYY>` against the group repository.[^evt-wg-governance-risk-and-regulatory-file-9677055e316b-05c3ca6e]
- **Reviewers**: Working groups assign the [Technical Committee](../governance/technical-committee.md) or designated TC GitHub review team as pull request reviewers.[^evt-wg-governance-risk-and-regulatory-file-9677055e316b-05c3ca6e]
- **Submission Deadline**: Reports are due by the final business day of the reporting month.[^evt-wg-governance-risk-and-regulatory-file-9677055e316b-05c3ca6e]
- **Review Window**: An asynchronous review period runs for 7 calendar days following submission.[^evt-wg-governance-risk-and-regulatory-file-9677055e316b-05c3ca6e]
- **Merge Conditions**: The report is merged once the TC approves or when the 7-day review window closes, whichever occurs sooner.[^evt-wg-governance-risk-and-regulatory-file-9677055e316b-05c3ca6e]

## Template Structure
Each monthly report includes seven standardized sections:[^evt-wg-governance-risk-and-regulatory-file-9677055e316b-05c3ca6e]
1. **Header Metadata**: Formal working group name, reporting period (`Month YYYY`), co-chair names and affiliations, and submission date (`YYYY-MM-DD`).
2. **Summary**: A concise 2–3 sentence overview summarizing monthly developments.
3. **Progress Against Objectives**: Concrete milestones, deliverables, and shipped artifacts mapped back to stated group objectives.
4. **Blockers and Risks**: Operational or technical impediments requiring TC awareness, or explicitly marked "None this month".
5. **Decisions Needed from the TC**: Specific, actionable requests requiring formal Technical Committee decision-making.
6. **Next Month's Focus**: The top 2–3 strategic priorities planned for the upcoming cycle.
7. **Metrics / Links**: References to merged pull requests, tracked issues, releases, meeting notes, or operational dashboards.

# Lifecycle History
The standardized reporting structure was adopted by foundational AAIF groups including [Governance, Risk & Regulatory Alignment](../working-groups/governance-risk-and-regulatory.md), [Observability & Traceability](../working-groups/observability-and-traceability.md), and [Taxonomy & Landscape](../working-groups/taxonomy-and-landscape.md).[^evt-wg-governance-risk-and-regulatory-pr-4][^evt-wg-observability-and-traceability-file-9677055e316b-93d6f75a][^evt-ws-taxonomy-landscape-file-9677055e316b-9ddc8f32]

[^evt-wg-governance-risk-and-regulatory-file-9677055e316b-05c3ca6e]: https://github.com/aaif/wg-governance-risk-and-regulatory/blob/bfcefbf1250c2d3d6b6f2dcf20829a7ab24136a2/reporting/TEMPLATE.md
[^evt-wg-governance-risk-and-regulatory-pr-4]: https://github.com/aaif/wg-governance-risk-and-regulatory/pull/4
[^evt-wg-observability-and-traceability-file-9677055e316b-93d6f75a]: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/reporting/TEMPLATE.md
[^evt-ws-taxonomy-landscape-file-9677055e316b-9ddc8f32]: https://github.com/aaif/ws-taxonomy-landscape/blob/6ac90f517a064054d4113b3331c8c06e380258b8/reporting/TEMPLATE.md
