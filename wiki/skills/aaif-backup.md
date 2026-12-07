---
type: skill
title: AAIF Backup Skill
description: Operational backup skill generating immutable, timestamped snapshots
  of AAIF Google Drive and local ops data prior to state modifications.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-backup/SKILL.md
tags:
- skills
- operations
- backup
- data-protection
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:20:19.417668+00:00'
sources:
- id: evt-community-events-file-91fd6707275c-36b98c09
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-backup/SKILL.md
  author: Rahul Parundekar
  last_modified: '2026-10-11T08:19:56-07:00'
---

# Overview
The `aaif-backup` skill captures immutable, versioned local snapshots of critical AAIF operational data prior to schema migrations, bulk cleanups, or administrative updates [^evt-community-events-file-91fd6707275c-36b98c09]. By default, it targets the AAIF Community Intake Ops Google Sheet, exporting it to `.xlsx`, while supporting arbitrary Google Drive files or local paths [^evt-community-events-file-91fd6707275c-36b98c09].

The skill complements [aaif-clean-data](../skills/aaif-clean-data.md) by providing a deterministic rollback path prior to risky intake modifications, and requires authentication verified by [aaif-check-setup](../skills/aaif-check-setup.md) [^evt-community-events-file-91fd6707275c-36b98c09].

# Architecture / Specification
Snapshots are managed through Python-driven utilities adhering to foundational AAIF operational rules [^evt-community-events-file-91fd6707275c-36b98c09]:
- **Tooling Constraints**: Drive access is restricted to the `gws` CLI. The skill requires native Google formats for Google Docs, Sheets, and Slides, exporting them directly to Office Open XML (`.docx`, `.xlsx`, `.pptx`) formats via Google APIs [^evt-community-events-file-91fd6707275c-36b98c09]. Desktop office suites like LibreOffice (`soffice`) and `unoconv` are barred to preserve formatting fidelity and embedded tokens [^evt-community-events-file-91fd6707275c-36b98c09].
- **Immutability and Storage**: Snapshots are written to `<dest>/<slug>/<UTC-timestamp>.<ext>` within the toolkit's `backups/` directory [^evt-community-events-file-91fd6707275c-36b98c09]. Existing archive files are never overwritten; successive executions create distinct timestamped records ensuring a complete audit and diff history [^evt-community-events-file-91fd6707275c-36b98c09].
- **Execution Interface**: The underlying engine `scripts/backup.py` accepts explicit Drive file IDs, local file paths, or custom target destinations via `--dest` [^evt-community-events-file-91fd6707275c-36b98c09].

[^evt-community-events-file-91fd6707275c-36b98c09]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-backup/SKILL.md
