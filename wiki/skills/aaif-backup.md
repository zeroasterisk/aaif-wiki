---
type: skill
title: AAIF Backup Skill
description: Operational backup skill generating immutable, timestamped snapshots
  of AAIF Google Drive sheets and local event operations data.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/backups/README.md
tags:
- community
- operations
- skills
- backup
- data-integrity
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:43:06.472895+00:00'
sources:
- id: evt-community-events-file-f922f666d0ff-e2dbe3f7
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/backups/README.md
  author: Rahul Parundekar
  last_modified: '2026-10-11T08:48:58-07:00'
- id: evt-community-events-pr-60
  resource: https://github.com/aaif/community-events/pull/60
  author: rparundekar
  last_modified: '2026-10-11T15:58:20+00:00'
---

# Overview
The `aaif-backup` skill captures local, versioned snapshots of critical community operational artifacts, including the AAIF Community Intake Ops spreadsheet and chapter asset files [^evt-community-events-file-f922f666d0ff-e2dbe3f7]. Each execution appends a standalone, immutable backup file to preserve complete chronological history without overwriting prior records [^evt-community-events-file-f922f666d0ff-e2dbe3f7].

# Architecture / Specification

## Storage Layout and Environments
The storage destination for snapshots depends on whether the toolkit is executed from a developer repository checkout or an installed agent plugin [^evt-community-events-file-f922f666d0ff-e2dbe3f7][^evt-community-events-pr-60]:
- **Repository Checkout**: Backups are written to the root `backups/` directory under `backups/<slug>/<UTC-timestamp>.<ext>` [^evt-community-events-file-f922f666d0ff-e2dbe3f7]. All binary artifacts (`.xlsx`, `.docx`, `.pptx`) are ignored by git to keep published repositories clean [^evt-community-events-file-f922f666d0ff-e2dbe3f7].
- **Installed Agent Plugin**: When executed inside agent runtimes such as [Goose](../resources/goose.md) or Claude Desktop, backups are stored in the user data directory (`~/Library/Application Support/AAIF/backups/` on macOS) to ensure state survives plugin updates and avoids polluting working directories [^evt-community-events-file-f922f666d0ff-e2dbe3f7][^evt-community-events-pr-60]. Backup directories are created with restrictive `0700` POSIX permissions [^evt-community-events-pr-60].

## Execution and Recovery
Backups can target default sheets or arbitrary Drive and local file paths [^evt-community-events-file-f922f666d0ff-e2dbe3f7]:
```bash
# Default Community Intake Ops backup
python3 <toolkit>/skills/aaif-backup/scripts/backup.py

# Explicit Drive ID or local file path
python3 <toolkit>/skills/aaif-backup/scripts/backup.py <driveFileId>
python3 <toolkit>/skills/aaif-backup/scripts/backup.py ./path/to/file.xlsx
```

Restoration is intentionally manual: operators copy values out of the snapshot rather than replacing target files wholesale, ensuring formula links, conditional formatting, and role tabs remain intact [^evt-community-events-file-f922f666d0ff-e2dbe3f7].

# References
- [Community Event Operations](../skills/community-event-operations.md)
- [AAIF Check Setup Skill](../skills/aaif-check-setup.md)

[^evt-community-events-file-f922f666d0ff-e2dbe3f7]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/backups/README.md
[^evt-community-events-pr-60]: https://github.com/aaif/community-events/pull/60
