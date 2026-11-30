---
type: skill
title: Community Event Operations
description: Procedural agent skill suite and validation toolchain executing AAIF
  chapter provisioning, estate synchronization, and data hygiene.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/AGENTS.md
tags:
- skills
- events
- operations
- community
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:21:10.229109+00:00'
sources:
- id: evt-community-events-file-a54ff182c7e8-2d5d5bf6
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/AGENTS.md
  author: Rahul Parundekar
  last_modified: '2026-10-11T08:48:58-07:00'
- id: evt-community-events-file-d236c244f6dc-0c36b708
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-create-chapter/SKILL.md
  author: Rahul Parundekar
  last_modified: '2026-10-11T08:48:58-07:00'
- id: evt-community-events-pr-60
  resource: https://github.com/aaif/community-events/pull/60
  author: rparundekar
  last_modified: '2026-10-11T15:58:20+00:00'
---

# Overview
Community Event Operations is a suite of agent skills and operational toolchains supporting the lifecycle of AAIF regional chapters, event tracker provisioning, data synchronization, and privacy-compliant estate audits[^evt-community-events-file-a54ff182c7e8-2d5d5bf6][^evt-community-events-pr-60].

# Architecture / Specification
The suite is packaged as a portable agent plugin designed for execution across local repository checkouts, Goose, and Claude Desktop[^evt-community-events-pr-60]. Its core operational components include:

- **Provisioning and Content Generation**: Skills including `aaif-create-chapter`, `aaif-create-event`, and `aaif-dayof-slides` generate and rebrand chapter deliverables across Google Workspace services using native APIs and OOXML manipulation[^evt-community-events-file-d236c244f6dc-0c36b708].
- **Estate Synchronization and Ingestion**: The `aaif-sync` and `aaif-clean-data` pipelines synchronize regional chapter CRMs with centralized Google Sheets and triage incoming participant requests[^evt-community-events-pr-60].
- **Strict PII Protection**: Because the toolkit operates on real organizer and attendee records (e.g., Slack directories and CRM sheets), operational scripts strictly forbid committing PII to git[^evt-community-events-file-a54ff182c7e8-2d5d5bf6]. Outputs are routed to git-ignored paths, tests employ synthetic data fixtures exclusively, and CI linters (`check_no_real_pii.py`) validate commit contents against allowlists[^evt-community-events-file-a54ff182c7e8-2d5d5bf6].
- **System Readiness and Portability**: The `aaif-check-setup` diagnostic utility validates tool and credential availability across operating system keychains, `.env` files, and environment variables prior to running operational tasks[^evt-community-events-pr-60].

# Lifecycle History
Maintained in the `aaif/community-events` repository. Updated in PR #60 to support non-technical desktop operators, decoupling runtime workflows from repository checkouts and introducing plugin portability guards[^evt-community-events-pr-60].

# References
- `AGENTS.md`
- `../guidelines/agent-plugin-portability.md`
- `../skills/aaif-check-setup.md`
- `../skills/aaif-create-chapter.md`
- `../skills/aaif-backup.md`

[^evt-community-events-file-a54ff182c7e8-2d5d5bf6]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/AGENTS.md
[^evt-community-events-file-d236c244f6dc-0c36b708]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-create-chapter/SKILL.md
[^evt-community-events-pr-60]: https://github.com/aaif/community-events/pull/60
