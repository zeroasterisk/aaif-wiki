---
type: skill
title: aaif-audit-slack
description: Read-only diagnostic skill auditing Slack channel coverage, organizer
  permissions, workspace hygiene, and unsolicited promotional spam.
resource: https://github.com/aaif/community-events/pull/61
tags:
- slack
- community
- audit
- moderation
- security
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:00:29.519906+00:00'
sources:
- id: evt-community-events-pr-61
  resource: https://github.com/aaif/community-events/pull/61
  author: rparundekar
  last_modified: '2026-10-15T19:42:34+00:00'
---

# Overview
`aaif-audit-slack` is an operational diagnostic and community hygiene skill that inspects the Agentic AI Foundation Slack workspace to audit channel coverage, organizer administrative permissions, and unsolicited commercial activity.[^evt-community-events-pr-61] It executes entirely read-only diagnostic checks and outputs findings directly to the terminal without persisting raw message text or thread data to disk.[^evt-community-events-pr-61]

# Architecture / Specification
The skill invokes Slack Web API read methods (`conversations.replies`, `search.messages`, `conversations.history`) governed by an internal method allowlist.[^evt-community-events-pr-61]

Key architectural rules and safeguards include:
- **Spam Signal Ranking:** Evaluates members by sales-pitch indicators, unsolicited direct message solicitations ("DM me"), LinkedIn account rental offers, money bait, and identical messages cross-posted across three or more public channels outside promotional rooms.[^evt-community-events-pr-61]
- **Untrusted Input Wrapping:** Message excerpts and display names are treated strictly as untrusted input, printed inside sanitized `<<msg>>` delimiters to prevent terminal escape or injection vulnerabilities.[^evt-community-events-pr-61]
- **Room and Bot Exclusions:** Shared vendor rooms (`ext-*`), organizer management channels (`*-organizers`), bot messages, and designated self-promotion channels are excluded from spam scoring.[^evt-community-events-pr-61]
- **Pagination Architecture:** Avoids unreliable upstream `oldest` timestamp parameters on `conversations.history` by paging chronologically and halting at window boundaries, while scanning thread replies across a configurable lookback window.[^evt-community-events-pr-61]
- **Human Governance Boundary:** Audit output generates investigative leads only; account suspension or deactivation remains strictly reserved for human administrators in the Slack console.[^evt-community-events-pr-61]

# Lifecycle History
Originally created for Slack workspace permission and channel tracking, PR #61 expanded the skill with `audit_spam.py` to identify predatory sales and account rental schemes.[^evt-community-events-pr-61]

# References
- [`aaif-sync`](../skills/aaif-sync.md)
- [`community-event-operations`](../skills/community-event-operations.md)

[^evt-community-events-pr-61]: https://github.com/aaif/community-events/pull/61
