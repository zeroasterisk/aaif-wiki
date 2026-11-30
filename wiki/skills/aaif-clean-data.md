---
type: skill
title: AAIF Clean Data Skill
description: Operational data hygiene skill normalizing Community Intake Ops sheets
  with provenance tracking and strict Google Workspace tool constraints.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-clean-data/WORKFLOW.md
tags:
- skills
- operations
- data-hygiene
- intake
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:18:43.616399+00:00'
sources:
- id: evt-community-events-file-f66a78711977-a26d3112
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-clean-data/WORKFLOW.md
  author: Rahul Parundekar
  last_modified: '2026-10-11T08:19:56-07:00'
---

# Overview
`aaif-clean-data` is an operational data normalization skill that audits, standardizes, and repairs community intake submissions in Google Sheets without silent modifications.[^evt-community-events-file-f66a78711977-a26d3112] Acting as the critical first phase of the broader chapter synchronization pipeline (`aaif-sync`), the skill ensures that applicant geographical data and contact details resolve properly before subsequent operations provision chapter assets or access rights.[^evt-community-events-file-f66a78711977-a26d3112]

# Architecture / Specification
The data cleaning workflow operates through strict execution phases and architectural constraints:
- **Tooling Constraints**: All reads, inspections, and updates must be executed using the `gws` CLI driven through Python.[^evt-community-events-file-f66a78711977-a26d3112] Headless office suites such as LibreOffice (`soffice`) and `unoconv` are strictly prohibited because they drop unrecognized OpenXML structures and replace brand typography with local system fonts.[^evt-community-events-file-f66a78711977-a26d3112] Google Docs and Sheets are edited natively via APIs, falling back to zip-part OOXML modifications only on actual Office files.[^evt-community-events-file-f66a78711977-a26d3112]
- **Execution Modes**: The workflow separates discovery from mutation. The `scan` mode runs read-only analysis to detect mechanical anomalies (e.g., whitespace trimming, LinkedIn URL normalization) and flag judgment issues (missing names, duplicate emails, unresolved cities).[^evt-community-events-file-f66a78711977-a26d3112] The `apply` mode applies approved diffs directly to the source `Form Responses` tab, writing an `Autofixes` column entry per modified row to preserve an audit trail.[^evt-community-events-file-f66a78711977-a26d3112]
- **Downstream Dependency Gating**: Unresolved intake rows (e.g., `City="Other"` without an extracted city) fail to resolve to a chapter and become invisible to subsequent synchronization steps, silently preventing CRM population and Google Drive access grants.[^evt-community-events-file-f66a78711977-a26d3112]

Related concepts include [aaif-sync](../skills/aaif-sync.md), [aaif-check-setup](../skills/aaif-check-setup.md), and [aaif-create-chapter](../skills/aaif-create-chapter.md).

[^evt-community-events-file-f66a78711977-a26d3112]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-clean-data/WORKFLOW.md
