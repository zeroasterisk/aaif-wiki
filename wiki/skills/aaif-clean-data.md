---
type: skill
title: AAIF Clean Data Skill
description: Operational data hygiene agent skill validating intake form gate columns,
  normalizing chapter records, and tracking provenance via diffs.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-clean-data/WORKFLOW.md
tags:
- skills
- data-hygiene
- intake
- sheets
- community-events
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:40:51.895710+00:00'
sources:
- id: evt-community-events-file-f66a78711977-a26d3112
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-clean-data/WORKFLOW.md
  author: Rahul Parundekar
  last_modified: '2026-10-11T08:19:56-07:00'
- id: evt-community-events-file-06572a96a58d-9d2d11f7
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/CHANGELOG.md
  author: Rahul Parundekar
  last_modified: '2026-10-11T08:48:58-07:00'
---

# Overview
The `aaif-clean-data` skill is an operational data hygiene skill that executes Phase 1 of the AAIF estate synchronization pipeline (`aaif-sync`), identifying and fixing formatting anomalies and missing chapter resolutions in the Intake Ops spreadsheet [^evt-community-events-file-f66a78711977-a26d3112]. It operates on the principle of non-silent modification: detecting issues, proposing explicit before-and-after diffs, and applying changes only upon operator approval [^evt-community-events-file-f66a78711977-a26d3112].

# Architecture / Specification
- **Pipeline Integration**: Acts as the gatekeeper for community event processing; unresolved city records are invisible to downstream tasks such as CRM creation and Google Drive permission provisioning [^evt-community-events-file-f66a78711977-a26d3112].
- **Operating Modes**:
  - `scan` (Default / Read-Only): Evaluates rows for mechanical corrections (whitespace collapsing, capitalization fixes, LinkedIn URL normalization) and flags records requiring human judgment (`City="Other"`, duplicate or invalid emails, missing applicant names) [^evt-community-events-file-f66a78711977-a26d3112].
  - `apply` (Write / Approval Gated): Ingests an approved JSON patch and applies targeted cell updates directly to the root `Form Responses` sheet, recording provenance in a dedicated `Autofixes` column [^evt-community-events-file-f66a78711977-a26d3112].
  - `chapter-flags`: Visual-only formatting mode highlighting unresolved `Other` cities in red across role tabs without altering data values [^evt-community-events-file-06572a96a58d-9d2d11f7].
- **Tooling Constraints**: Mandates using Python driven by the `gws` Google Workspace CLI and Google Workspace APIs [^evt-community-events-file-f66a78711977-a26d3112]. Strictly prohibits headless desktop suites like LibreOffice (`soffice`) or `unoconv`, which corrupt font mappings and strip native Google Docs/Sheets features [^evt-community-events-file-f66a78711977-a26d3112].
- **Multi-Role Intake Gates**: Supports independent Yes/No gate columns for Organizers, Hosts, Speakers, and Collaborators, ensuring applicants seeking multiple roles populate all applicable destination tabs [^evt-community-events-file-06572a96a58d-9d2d11f7].

# Lifecycle History
- Standardized `scan` and `apply` execution modes, `Autofixes` provenance logging, and multi-role Yes/No gate migration [^evt-community-events-file-f66a78711977-a26d3112][^evt-community-events-file-06572a96a58d-9d2d11f7].

# References
- Front-door pipeline: [../skills/aaif-sync.md](../skills/aaif-sync.md)
- Community operations: [../skills/community-event-operations.md](../skills/community-event-operations.md)

[^evt-community-events-file-06572a96a58d-9d2d11f7]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/CHANGELOG.md
[^evt-community-events-file-f66a78711977-a26d3112]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-clean-data/WORKFLOW.md
