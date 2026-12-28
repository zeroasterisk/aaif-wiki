---
type: skill
title: AAIF Intake Data Cleaning Skill
description: Operational data hygiene skill that audits, normalizes, and flags community
  intake submissions with explicit approval and audit provenance.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-clean-data/WORKFLOW.md
tags:
- community
- operations
- data-hygiene
- intake
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:56:12.641350+00:00'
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
The `aaif-clean-data` skill orchestrates Phase 1 of the AAIF community estate sync pipeline, auditing and sanitizing Google Sheets intake data prior to downstream role derivation.[^evt-community-events-file-f66a78711977-a26d3112] It inspects incoming submissions on `Form Responses`, surfaces mechanical normalization proposals, and applies approved updates while recording row-level provenance in an `Autofixes` column.[^evt-community-events-file-f66a78711977-a26d3112]

# Architecture / Specification
The engine (`scripts/clean.py`) enforces deterministic data handling and protects against silent state corruption across the estate.[^evt-community-events-file-f66a78711977-a26d3112]

- **Operational Modes**: Operates in a default read-only `scan` mode generating structured JSON or human-readable change diffs, and an explicit `apply` mode requiring approved change sets passed via isolated temporary files.[^evt-community-events-file-f66a78711977-a26d3112]
- **Normalization Scope**: Automatically proposes whitespace trimming, case correction for personal and city names, and LinkedIn URL canonicalization while flagging missing emails, duplicate identities, or unresolvable locations for human triage.[^evt-community-events-file-f66a78711977-a26d3112]
- **City Resolution Hierarchy**: Reconciles submissions where `City="Other"` by evaluating `Extracted City` and preserving any existing `Resolved City`, ensuring applicants are not omitted from regional CRMs and Drive grants.[^evt-community-events-file-f66a78711977-a26d3112]
- **Review Flagging**: Installs non-destructive, cell-scoped conditional formatting rules via `clean.py chapter-flags` to mark unresolved `Other` entries in red across role tabs without modifying underlying cell values.[^evt-community-events-file-06572a96a58d-9d2d11f7]
- **Tooling Constraints**: Drives all spreadsheet modifications through the `gws` CLI and Python using official Google Workspace APIs or direct OOXML zip surgery, strictly prohibiting desktop office suites or headless wrappers (such as LibreOffice or `soffice`) that alter typography or corrupt XML structures.[^evt-community-events-file-f66a78711977-a26d3112]

# Lifecycle History
Evolved to support multi-role intake gates and dedicated collaborator tracking tabs while remaining anchored as the initial validation gate in automated estate synchronization.[^evt-community-events-file-06572a96a58d-9d2d11f7]

# References
- Operates as the initial gate for [community-event-operations](../skills/community-event-operations.md).
- Feeds normalized identity records into [aaif-sync](../skills/aaif-sync.md).

[^evt-community-events-file-06572a96a58d-9d2d11f7]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/CHANGELOG.md
[^evt-community-events-file-f66a78711977-a26d3112]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-clean-data/WORKFLOW.md
