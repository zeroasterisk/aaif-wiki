---
type: skill
title: aaif-create-chapter
description: Operational provisioning skill automating local AAIF chapter asset generation,
  directory scaffolding, and cap enforcement under community intake policies.
resource: https://github.com/aaif/community-events/pull/69
tags:
- skills
- community
- operations
- chapters
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:32:25.014196+00:00'
sources:
- id: evt-community-events-pr-69
  resource: https://github.com/aaif/community-events/pull/69
  author: rparundekar
  last_modified: '2026-11-12T19:19:20+00:00'
---

# Overview
`aaif-create-chapter` is an operational agent skill that automates the provisioning of local Agentic AI Foundation community chapters [^evt-community-events-pr-69]. The skill handles Google Drive directory scaffolding, tracker registration, and compliance verification for newly accepted community organizers.

# Architecture / Specification
The provisioning process enforces operational safety boundaries prior to asset creation:
- **Chapter Cap Enforcement**: Evaluates the global chapter roster against the operational cap of 125 chapters (raised from 100 to unblock provisioning for approved organizers in cities such as Columbus and Philadelphia) [^evt-community-events-pr-69].
- **Drive Folder Scaffolding**: Provisions standard chapter folder hierarchies, templates, and permissions in Google Drive via `create_chapter.py` under strict cap validation [^evt-community-events-pr-69].
- **Sync Pipeline Integration**: Synchronizes newly provisioned chapter metadata into active event feeds via `sync_chapters.py` under automated test coverage [^evt-community-events-pr-69].

[^evt-community-events-pr-69]: https://github.com/aaif/community-events/pull/69
