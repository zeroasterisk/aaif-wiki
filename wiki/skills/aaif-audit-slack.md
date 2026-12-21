---
type: skill
title: AAIF Audit Slack
description: Read-only operational audit skill executing independent checks on chapter
  channel coverage, organizer rosters, topic activity, and member composition.
resource: https://github.com/aaif/community-events/blob/a411604181e6a15dc2278221bc7501c8bb3c49fc/skills/aaif-audit-slack/SKILL.md
tags:
- skills
- community
- slack
- audit
- operations
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:02:51.631027+00:00'
sources:
- id: evt-community-events-file-91886a9e0653-92673e4e
  resource: https://github.com/aaif/community-events/blob/a411604181e6a15dc2278221bc7501c8bb3c49fc/skills/aaif-audit-slack/SKILL.md
  author: Rahul Parundekar
  last_modified: '2026-11-01T11:56:54-08:00'
---

# Overview

The `aaif-audit-slack` skill is a read-only operational audit tool that evaluates the health, channel coverage, and membership composition of the community Slack workspace.[^evt-community-events-file-91886a9e0653-92673e4e] Serving as phase 8 of the estate synchronization pipeline (`aaif-sync`), it acts as an independent verification step executed from a separate code path than writing engines to detect and report configuration drifts at their upstream source.[^evt-community-events-file-91886a9e0653-92673e4e]

# Architecture / Specification

### Audit Engines and Measurement Layers

The skill structures workspace verification across three core reporting engines, one shared activity measurement layer, and an on-demand detection utility:[^evt-community-events-file-91886a9e0653-92673e4e]

- **Organizers Audit (`audit_organizers.py`):** Verifies that every local chapter possesses public and dedicated `-organizers` channels and confirms accepted leadership rosters are present.[^evt-community-events-file-91886a9e0653-92673e4e]
- **Topics Audit (`audit_topics.py`):** Evaluates subject-matter rooms for activity, message cadence, and discoverability for newcomers.[^evt-community-events-file-91886a9e0653-92673e4e]
- **Members Audit (`audit_members.py`):** Analyzes workspace membership composition from the perspective of standard community participants.[^evt-community-events-file-91886a9e0653-92673e4e]
- **Activity Measurement (`audit_activity.py`):** Supplies telemetry regarding last human messages, message volume, and distinct posters per channel to feed topic and member assessments.[^evt-community-events-file-91886a9e0653-92673e4e]
- **Spam Scanner (`audit_spam.py`):** An on-demand terminal utility scanning public channels, threads, and authorized direct message query scopes for unsolicited commercial pitches or cross-posted message duplication without mutating state.[^evt-community-events-file-91886a9e0653-92673e4e]
- **Report Aggregator (`summarize_audits.py`):** Compiles findings into a single consolidated HTML deliverable with an executive prioritization ranking actionable remediations.[^evt-community-events-file-91886a9e0653-92673e4e]

### Operational Invariants and Constraints

- **Strict Read-Only Execution:** The skill performs zero mutations in Slack; discrepancies must be addressed at the system of record (such as intake records via `aaif-clean-data`) before re-running the synchronization pipeline.[^evt-community-events-file-91886a9e0653-92673e4e]
- **Tooling Constraints:** File operations strictly mandate native Google Workspace APIs via the `gws` CLI and Python. Third-party suites such as LibreOffice are prohibited to prevent font substitution and OOXML degradation.[^evt-community-events-file-91886a9e0653-92673e4e]

# References

- [AAIF Sync](../skills/aaif-sync.md)
- [AAIF Clean Data](../skills/aaif-clean-data.md)
- [Community Event Operations](../skills/community-event-operations.md)

[^evt-community-events-file-91886a9e0653-92673e4e]: https://github.com/aaif/community-events/blob/a411604181e6a15dc2278221bc7501c8bb3c49fc/skills/aaif-audit-slack/SKILL.md
