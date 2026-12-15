---
type: skill
title: AAIF Slack Audit Skill
description: Operational agent skill auditing community Slack workspace coverage,
  channel rosters, and member sales solicitation or account rental spam.
resource: https://github.com/aaif/community-events/pull/61
tags:
- slack
- community-operations
- audit
- moderation
- spam-detection
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:46:04.287667+00:00'
sources:
- id: evt-community-events-pr-61
  resource: https://github.com/aaif/community-events/pull/61
  author: rparundekar
  last_modified: '2026-10-15T19:42:34+00:00'
---

# Overview

The AAIF Slack Audit Skill provides operational, read-only inspection scripts that assess channel coverage, organizer channel rosters, and community spam signals across public Slack conversations [^evt-community-events-pr-61]. Its primary objective is to equip community moderators with automated operational visibility without modifying channel state or exposing private communications [^evt-community-events-pr-61].

Within the broader community toolchain, this skill operates as a specialized audit diagnostic alongside [Community Event Operations](community-event-operations.md) and [Data Cleaning](aaif-clean-data.md) routines.

# Architecture / Specification

The skill includes dedicated scripts such as `audit_spam.py` that perform heuristic analysis against workspace conversations [^evt-community-events-pr-61]:
- **Pattern Detection**: Identifies pitch signals including unsolicited service and partnership proposals, repetitive "DM me" bait, LinkedIn account rental offers, and multi-channel cross-posting (posting identical messages across three or more channels) [^evt-community-events-pr-61].
- **Scope Boundaries**: Inspects public channels, associated thread replies, and token-owner direct messages accessed via `search.messages` [^evt-community-events-pr-61]. Shared vendor rooms (`ext-*`) and organizer coordination channels (`*-organizers`) are strictly excluded from moderation scoring [^evt-community-events-pr-61].
- **Output Sandboxing**: Results print exclusively to standard output with message snippets enclosed in explicit boundary delimiters (`<<msg>>`) to prevent prompt injection or terminal manipulation [^evt-community-events-pr-61]. Message text is never written to disk [^evt-community-events-pr-61].
- **API Paging Reliability**: To prevent Slack API message-dropping anomalies observed when querying with `oldest=`, scanning routines page conversations from recent history backwards to the window threshold without relying on the API parameter [^evt-community-events-pr-61].

# Lifecycle History

Originally introduced to track channel roster activity, the skill expanded in October 2026 under PR #61 to incorporate sales pitch and account rental detection, adding `conversations.replies` and `search.messages` to the authorized Slack API method allowlist [^evt-community-events-pr-61].

[^evt-community-events-pr-61]: https://github.com/aaif/community-events/pull/61
