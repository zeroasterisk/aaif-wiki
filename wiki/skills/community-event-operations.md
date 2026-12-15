---
type: skill
title: Community Event Operations
description: Operational automation toolchain and procedural agent skill suite managing
  AAIF chapter lifecycles, asset generation, and community intake.
resource: https://github.com/aaif/community-events/pull/60
tags:
- community
- operations
- skills
- automation
- toolchain
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:43:06.472895+00:00'
sources:
- id: evt-community-events-pr-60
  resource: https://github.com/aaif/community-events/pull/60
  author: rparundekar
  last_modified: '2026-10-11T15:58:20+00:00'
---

# Overview
The `community-event-operations` suite provides an automated toolchain and procedural agent skill collection that executes administrative, scheduling, intake, and asset-generation workflows for regional Agentic AI Foundation chapters [^evt-community-events-pr-60]. The system supports dual execution profiles: local development checkouts and installed agent plugins executing within desktop runtimes such as [Goose](../resources/goose.md) or Claude Desktop [^evt-community-events-pr-60].

# Architecture / Specification

## Plugin Portability and Execution Isolation
To support non-technical chapter leads running skills from installed client plugins without traditional shell environments, the operational framework enforces strict execution portability rules [^evt-community-events-pr-60]:
- **Relative Skill Resolution**: Skill scripts and reference files resolve internal resources relative to `<skill-root>` rather than relying on absolute checkout roots or manipulated `PYTHONPATH` environments [^evt-community-events-file-d236c244f6dc-0c36b708][^evt-community-events-pr-60].
- **Isolated Data Directory**: In an installed plugin environment (such as Goose git clones or Claude Desktop `.git`-less plugin caches), mutable writes—including caches, operational reports, pulse drafts, and local backups—are directed to `~/Library/Application Support/AAIF` on macOS rather than polluting the user's current working directory [^evt-community-events-file-f922f666d0ff-e2dbe3f7][^evt-community-events-pr-60].
- **Standardized Secret Lookup**: Credentials for services (including Google Workspace, Slack, and Luma) resolve through a unified precedence order: process environment variables, repository `.env` files, and the system macOS Keychain [^evt-community-events-pr-60].

## Operational Skill Ecosystem
The toolchain coordinates modular procedural skills across the community operations lifecycle [^evt-community-events-pr-60]:
- Environment and credential auditing via [aaif-check-setup](../skills/aaif-check-setup.md) [^evt-community-events-pr-60].
- Automated chapter provisioning and OOXML rebrand routines via [aaif-create-chapter](../skills/aaif-create-chapter.md) [^evt-community-events-file-d236c244f6dc-0c36b708].
- Immutable data snapshots and recovery management via [aaif-backup](../skills/aaif-backup.md) [^evt-community-events-file-f922f666d0ff-e2dbe3f7][^evt-community-events-pr-60].

# References
- [AAIF Check Setup Skill](../skills/aaif-check-setup.md)
- [AAIF Create Chapter Skill](../skills/aaif-create-chapter.md)
- [AAIF Backup Skill](../skills/aaif-backup.md)
- [Goose](../resources/goose.md)

[^evt-community-events-pr-60]: https://github.com/aaif/community-events/pull/60
