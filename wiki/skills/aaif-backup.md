---
type: skill
title: AAIF Backup Skill
description: Operational backup skill capturing immutable, timestamped local snapshots
  of critical Google Workspace and filesystem data prior to stateful operations.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-backup/SKILL.md
tags:
- skills
- community-events
- backup
- disaster-recovery
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:53:08.279104+00:00'
sources:
- id: evt-community-events-file-91fd6707275c-36b98c09
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-backup/SKILL.md
  author: Rahul Parundekar
  last_modified: '2026-10-11T08:19:56-07:00'
---

# Overview

The `aaif-backup` skill creates versioned, immutable local file snapshots of essential AAIF operational assets—including the central Community Intake Ops sheet, local workbooks, and Google Drive resources—prior to high-risk mutations such as schema migrations or batch data normalization[^evt-community-events-file-91fd6707275c-36b98c09]. Snapshots are written using a write-once convention where previous backup files are never overwritten, preserving a complete audit and diff trail for disaster recovery[^evt-community-events-file-91fd6707275c-36b98c09].

# Architecture / Specification

### Snapshot Hierarchy and Naming
Local backup archives are organized hierarchically under the designated destination path using slugified entity labels and ISO UTC timestamps[^evt-community-events-file-91fd6707275c-36b98c09]:

```
<dest>/<slug>/<UTC-timestamp>.<ext>
# Example:
backups/aaif-community-intake-ops/2026-07-03T142530Z.xlsx
```

When backing up native Google Workspace files (Docs, Sheets, Slides), the export engine automatically converts items to corresponding Office formats (`.docx`, `.xlsx`, `.pptx`) using authenticated calls via `gws`[^evt-community-events-file-91fd6707275c-36b98c09]. Local file targets are mirrored verbatim.

### Engine Constraints
- **Tooling Parity:** Drive operations must route through the `gws` CLI driven by Python; desktop office runtimes (e.g., LibreOffice / `soffice`) and conversion utilities (`unoconv`) are prohibited from converting or previewing documents to prevent font substitutions or silent OOXML corruption[^evt-community-events-file-91fd6707275c-36b98c09].
- **Immutability:** Each invocation writes a discrete, newly allocated file; existing snapshots cannot be replaced or truncated by subsequent runs[^evt-community-events-file-91fd6707275c-36b98c09].

# References
- AAIF Community Events Repository: `skills/aaif-backup/SKILL.md`[^evt-community-events-file-91fd6707275c-36b98c09]

[^evt-community-events-file-91fd6707275c-36b98c09]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-backup/SKILL.md
