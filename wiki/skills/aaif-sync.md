---
type: skill
title: AAIF Sync Pipeline Skill
description: Automated pipeline coordinating community chapter synchronization, CRM
  records, access control gates, and Slack channel audits.
resource: https://github.com/aaif/community-events/pull/57
tags:
- skills
- community
- automation
- sync
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:15:03.793497+00:00'
sources:
- id: evt-community-events-pr-57
  resource: https://github.com/aaif/community-events/pull/57
  author: rparundekar
  last_modified: '2026-10-07T03:29:07+00:00'
---

# Overview
The `aaif-sync` skill coordinates state synchronization across community spreadsheets, local chapter metadata, CRM trackers, access control permissions, and Slack channels [^evt-community-events-pr-57].

# Architecture / Specification
The pipeline coordinates estate synchronization through shared resolution utilities in `lib/aaif_events/cities.py` [^evt-community-events-pr-57]. It routes city records through a unified `chapter_for()` resolver across multiple pipeline phases:
- **Chapter Synchronization (`sync_chapters`)**: Resolves municipal chapter references to target administrative entities, updating chapter documentation and `About` records [^evt-community-events-pr-57].
- **CRM and Access Synchronization (`sync_crm`, `sync_access`)**: Maps intake records to valid regional chapters before evaluating access gating criteria, preventing duplicate chapter assignments [^evt-community-events-pr-57].
- **Slack Audit Integration**: Reconciles membership and organizer permissions in chapter-specific channels with central intake rosters [^evt-community-events-pr-57].

# Lifecycle History
Consolidated in PR #57 of `aaif/community-events` to enforce atomic chapter resolution when transitioning municipal chapters into country-level organizations [^evt-community-events-pr-57].

[^evt-community-events-pr-57]: https://github.com/aaif/community-events/pull/57
