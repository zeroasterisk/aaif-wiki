---
type: skill
title: aaif-backup
description: Operational backup skill capturing immutable, timestamped local snapshots
  of AAIF Google Drive sheets and chapter operational documents.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/backups/README.md
tags:
- skills
- community
- operations
- backup
- data-hygiene
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:57:23.970542+00:00'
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
The `aaif-backup` skill provides deterministic, offline snapshots of critical operational artifacts in the AAIF community estate.[^evt-community-events-file-f922f666d0ff-e2dbe3f7] Part of the [`../skills/community-event-operations.md`](../skills/community-event-operations.md) suite, it captures immutable point-in-time copies of files such as the Community Intake Ops sheet and chapter attendee trackers prior to destructive batch edits or sync runs.[^evt-community-events-file-f922f666d0ff-e2dbe3f7]

# Architecture / Specification
The backup architecture ensures non-destructive auditability across host environments:[^evt-community-events-file-f922f666d0ff-e2dbe3f7][^evt-community-events-pr-60]

- **Snapshot Layout**: Snapshots are written as `backups/<slug>/<UTC-timestamp>.<ext>` (e.g., `backups/aaif-community-intake-ops/2026-07-03T142530Z.xlsx`).[^evt-community-events-file-f922f666d0ff-e2dbe3f7]
- **Immutability**: Each invocation produces a new timestamped file with restricted permissions (0700); existing snapshots are never overwritten, allowing chronological version reconstruction.[^evt-community-events-file-f922f666d0ff-e2dbe3f7][^evt-community-events-pr-60]
- **Storage Isolation**: In a git checkout, backups live in the root `backups/` directory (git-ignored); when executed inside installed plugins (e.g., Goose or Claude Desktop), writes are routed to `~/Library/Application Support/AAIF/backups/` to persist across plugin cache updates.[^evt-community-events-file-f922f666d0ff-e2dbe3f7][^evt-community-events-pr-60]
- **Restoration Protocol**: Restorations are manual and deliberate; for spreadsheet artifacts with role-tab formulas and conditional formats, values are copied back from snapshots rather than performing full file overwrites.[^evt-community-events-file-f922f666d0ff-e2dbe3f7]

# Lifecycle History
Standardized alongside plugin portability updates in PR #60 to prevent workspace clutter and preserve local history across isolated agent execution environments.[^evt-community-events-pr-60]

[^evt-community-events-file-f922f666d0ff-e2dbe3f7]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/backups/README.md
[^evt-community-events-pr-60]: https://github.com/aaif/community-events/pull/60
