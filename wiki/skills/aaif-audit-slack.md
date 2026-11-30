---
type: skill
title: aaif-audit-slack
description: Read-only Slack workspace audit skill evaluating chapter coverage, organizer
  rosters, channel activity, and vendor or rental sales spam signals.
resource: https://github.com/aaif/community-events/pull/61
tags:
- skills
- slack
- community
- audit
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:22:37.542945+00:00'
sources:
- id: evt-community-events-pr-61
  resource: https://github.com/aaif/community-events/pull/61
  author: rparundekar
  last_modified: '2026-10-15T19:42:34+00:00'
---

# Overview

The `aaif-audit-slack` operational skill provides read-only diagnostic audits of the AAIF Slack workspace [^evt-community-events-pr-61]. It evaluates community chapter coverage, organizer channel rosters, overall channel messaging health, and scans for commercial spam signals including unsolicited direct message sales pitches and LinkedIn account rental solicitations [^evt-community-events-pr-61].

# Architecture / Specification

## Spam and Sales Audit Engine

Through `audit_spam.py`, the skill executes an on-demand, read-only audit ranking community members across high-risk sales and commercial patterns [^evt-community-events-pr-61]:
- Services, consulting, and unsolicited partnership pitches.
- Direct-message baiting (such as explicit "DM me" sequences).
- LinkedIn-account rental solicitations.
- Unsolicited financial or money solicitations.
- Identical cross-posting across three or more public channels.
- Commercial pitches posted outside authorized promotion channels.

## Scope, Privacy, and Execution Boundaries

To safeguard community privacy and ensure strict boundary controls:
- **No Disk Logging:** Output is rendered exclusively to the terminal; no message bodies are stored to disk [^evt-community-events-pr-61].
- **Untrusted Input Sanitization:** Message extracts are rendered inside `<<msg>>` boundary markers, and raw marker tokens (`<<` / `>>`) inside text or display names are sanitized before display [^evt-community-events-pr-61].
- **Excluded Spaces:** Shared vendor rooms (`ext-*`) and designated organizer channels (`*-organizers`) are omitted from scoring [^evt-community-events-pr-61].
- **Human Governance Gate:** The audit outputs investigative leads, not automatic enforcement; member deactivation remains an administrative action requiring human sign-off [^evt-community-events-pr-61].
- **API Boundary Controls:** Requires read-only methods `conversations.replies` and `search.messages` under `aaif_events.slack.ALLOWED_METHODS` [^evt-community-events-pr-61]. Direct message search reaches only the token owner's direct message history to spot inbound rental offers [^evt-community-events-pr-61].
- **Paging Robustness:** Due to upstream Slack API unreliability when passing `oldest=` parameters to `conversations.history`, the script pages backwards without `oldest` and self-terminates at window thresholds, highlighting incomplete channel scans explicitly [^evt-community-events-pr-61].

# References

- Community Event Operations: [community-event-operations.md](community-event-operations.md)
- Community Events Eval Suite: [community-events-eval-suite.md](../resources/community-events-eval-suite.md)

[^evt-community-events-pr-61]: https://github.com/aaif/community-events/pull/61
