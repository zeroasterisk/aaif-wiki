---
type: skill
title: AAIF Audit Slack
description: Read-only community operations skill auditing Slack chapter channels,
  organizer rosters, topic rooms, and member engagement.
resource: https://github.com/aaif/community-events/blob/a411604181e6a15dc2278221bc7501c8bb3c49fc/skills/aaif-audit-slack/SKILL.md
tags:
- community
- slack
- audit
- operations
- skills
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:34:03.901136+00:00'
sources:
- id: evt-community-events-file-91886a9e0653-92673e4e
  resource: https://github.com/aaif/community-events/blob/a411604181e6a15dc2278221bc7501c8bb3c49fc/skills/aaif-audit-slack/SKILL.md
  author: Rahul Parundekar
  last_modified: '2026-11-01T11:56:54-08:00'
---

# Overview
`aaif-audit-slack` is an operational agent skill that audits the community Slack workspace and generates a unified HTML report detailing chapter channel coverage, organizer rosters, topic room activity, and membership composition [^evt-community-events-file-91886a9e0653-92673e4e]. It serves as phase 8 of the estate synchronization pipeline (`aaif-sync`), providing an independent read-only check on state populated by preceding sync stages [^evt-community-events-file-91886a9e0653-92673e4e].

# Architecture / Specification
The skill executes through three primary reporting engines, a shared measurement layer, and an on-demand detection utility, strictly enforcing read-only operation [^evt-community-events-file-91886a9e0653-92673e4e]:

- **Organizers Report (`audit_organizers.py`):** Verifies that every local chapter has public and organizer channels populated with accepted community organizers [^evt-community-events-file-91886a9e0653-92673e4e].
- **Topics Report (`audit_topics.py`):** Identifies inactive, redundant, or orphaned subject-matter channels and evaluates newcomer discoverability [^evt-community-events-file-91886a9e0653-92673e4e].
- **Members Report (`audit_members.py`):** Analyzes the workspace from the perspective of standard community members [^evt-community-events-file-91886a9e0653-92673e4e].
- **Activity Measurement Layer (`audit_activity.py`):** Supplies channel metrics including last human message timestamp, overall message volume, and distinct poster counts [^evt-community-events-file-91886a9e0653-92673e4e].
- **Spam Engine (`audit_spam.py`):** Conducts on-demand heuristic scans across public channels, message threads, and authorized searches for spam patterns, unauthorized partnership solicitations, or token abuse [^evt-community-events-file-91886a9e0653-92673e4e]. Deactivation remains an explicit human administrative action [^evt-community-events-file-91886a9e0653-92673e4e].
- **Summary Deliverable (`summarize_audits.py`):** Synthesizes engine outputs into a consolidated HTML index highlighting priority action items for community operations [^evt-community-events-file-91886a9e0653-92673e4e].

Tooling rules mandate interaction exclusively via Python and the `gws` Google Workspace CLI, using native Google APIs for document rendering and prohibiting LibreOffice or headless office suites to avoid typography and formatting corruption [^evt-community-events-file-91886a9e0653-92673e4e].

# References
- [AAIF Sync](../skills/aaif-sync.md)
- [AAIF Clean Data](../skills/aaif-clean-data.md)
- [Community Event Operations](../skills/community-event-operations.md)

[^evt-community-events-file-91886a9e0653-92673e4e]: https://github.com/aaif/community-events/blob/a411604181e6a15dc2278221bc7501c8bb3c49fc/skills/aaif-audit-slack/SKILL.md
