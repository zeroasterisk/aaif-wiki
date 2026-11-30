---
type: skill
title: AAIF Backup Skill
description: Operational backup skill generating immutable, timestamped snapshots
  of AAIF Google Drive and local operational files under strict PII controls.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/backups/README.md
tags:
- skills
- backups
- security
- community-events
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:21:10.229109+00:00'
sources:
- id: evt-community-events-file-f922f666d0ff-e2dbe3f7
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/backups/README.md
  author: Rahul Parundekar
  last_modified: '2026-10-11T08:48:58-07:00'
- id: evt-community-events-file-a54ff182c7e8-2d5d5bf6
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/AGENTS.md
  author: Rahul Parundekar
  last_modified: '2026-10-11T08:48:58-07:00'
- id: evt-community-events-pr-60
  resource: https://github.com/aaif/community-events/pull/60
  author: rparundekar
  last_modified: '2026-10-11T15:58:20+00:00'
---

# Overview
`aaif-backup` is an operational agent skill in the AAIF community events suite designed to capture immutable, versioned snapshots of operational files, including the central Community Intake Ops spreadsheet and chapter-specific Google Drive assets[^evt-community-events-file-f922f666d0ff-e2dbe3f7].

# Architecture / Specification
The skill enforces backup isolation, immutability, and security across execution environments:

- **Storage Layout and Portability**: When executed inside a local repository checkout, backups are written to `backups/<slug>/<UTC-timestamp>.<ext>`[^evt-community-events-file-f922f666d0ff-e2dbe3f7]. When executed from an installed desktop plugin harness (such as Goose or Claude Desktop), writes are routed outside the current working directory to the system application data directory (e.g., `~/Library/Application Support/AAIF/backups/` on macOS)[^evt-community-events-file-f922f666d0ff-e2dbe3f7][^evt-community-events-pr-60].
- **Immutability and Non-Destructive Storage**: Each backup operation generates a newly created, immutable timestamped file without overwriting existing snapshots, maintaining an auditable chronological record[^evt-community-events-file-f922f666d0ff-e2dbe3f7]. Backup directories are created with restrictive permissions (`0700`)[^evt-community-events-pr-60].
- **PII Containment and Git Isolation**: All backup directories and resulting binary artifacts (`.xlsx`, `.docx`, `.pptx`) are strictly git-ignored to prevent personally identifiable information (PII) from entering version control[^evt-community-events-file-a54ff182c7e8-2d5d5bf6][^evt-community-events-file-f922f666d0ff-e2dbe3f7].
- **Manual Restoration Protocol**: Restoring backups is an explicit, manual process. For complex multi-tab spreadsheets such as the Community Intake Ops sheet, restoration is performed by selective value recovery rather than overwriting the entire workbook to preserve formulas and conditional formatting[^evt-community-events-file-f922f666d0ff-e2dbe3f7].

# Lifecycle History
Developed in `aaif/community-events`. Updated in PR #60 to isolate file output paths via `aaif_events.datadir`, enforce 0700 file system permissions, and support `.git`-less installed plugin runtime environments[^evt-community-events-pr-60].

# References
- `backups/README.md`
- `skills/aaif-backup/SKILL.md`
- `../guidelines/agent-plugin-portability.md`
- `../skills/community-event-operations.md`

[^evt-community-events-file-a54ff182c7e8-2d5d5bf6]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/AGENTS.md
[^evt-community-events-file-f922f666d0ff-e2dbe3f7]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/backups/README.md
[^evt-community-events-pr-60]: https://github.com/aaif/community-events/pull/60
