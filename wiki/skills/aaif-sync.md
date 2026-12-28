---
type: skill
title: AAIF Sync Automation Skill
description: Front-door community estate synchronization skill reconciling Google
  Drive chapters, intake sheet status, and CRM organizer records under strict human-supervised
  removal gating.
resource: https://github.com/aaif/community-events/pull/62
tags:
- skills
- community-events
- synchronization
- chapter-operations
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:07:29.881334+00:00'
sources:
- id: evt-community-events-pr-62
  resource: https://github.com/aaif/community-events/pull/62
  author: rparundekar
  last_modified: '2026-11-02T07:31:04+00:00'
- id: evt-community-events-pr-64
  resource: https://github.com/aaif/community-events/pull/64
  author: rparundekar
  last_modified: '2026-11-04T00:51:10+00:00'
---

# Overview
The `aaif-sync` skill serves as the unified orchestration pipeline synchronizing community operational records across the Agentic AI Foundation estate, including Google Drive chapter workspaces, intake spreadsheets, Slack directories, and CRM registers [^evt-community-events-pr-62]. The synchronization pipeline ensures that only vetted, accepted community leaders receive administrative chapter provisioning and public listing [^evt-community-events-pr-62].

The skill functions as a core governance mechanism within [community-event-operations](../skills/community-event-operations.md), triggering subsidiary provisioning through [aaif-create-chapter](../skills/aaif-create-chapter.md) when qualifying local organizer thresholds are satisfied [^evt-community-events-pr-62].

# Architecture / Specification

## Organizer Gating and Provisioning Detection
The CRM synchronization engine (`sync_crm`) inspects regional intake rows and Drive folder inventories to identify unprovisioned locations [^evt-community-events-pr-62]:
- **Accepted Organizer Requirement**: The directive recommending chapter creation ("No chapter folder, run aaif-create-chapter") is restricted exclusively to cities with an accepted organizer [^evt-community-events-pr-62]. Foundation operational staff are excluded from triggering chapter recommendations [^evt-community-events-pr-62].
- **Aggregate Counting**: Cities possessing applicant, prospective host, or speaker records without an accepted organizer are emitted solely as aggregate numeric counts in stdout and `--json-out` reporting, preventing premature chapter initialization [^evt-community-events-pr-62].
- **Geographic Normalization**: Intake dropdown fields fold historic city answers (e.g., folding Tokyo into Japan) to maintain consistency with authoritative chapter directories [^evt-community-events-pr-64].

## Human-in-the-Loop Removal Governance
To prevent public intake submissions or accidental name collisions from dropping authorized organizers, chapter synchronization (`sync_chapters`) enforces an explicit split between discovery and deletion [^evt-community-events-pr-62]:
- **Proposal Generation**: When an intake record matches an organizer name in a city under a non-qualifying status and lacks qualifying status elsewhere, the sync marks the organizer for proposed removal rather than automated deletion [^evt-community-events-pr-62].
- **Execution Gating**: Standard write passes (`--write`) never delete records. Deletion requires an explicit, operator-supervised run using `--write --apply-removals` after human review of cited status entries [^evt-community-events-pr-62].
- **Integrity Safeguards**: Historical entries unknown to the intake form (including legacy records) are preserved, and any removal that would result in a completely empty organizer cell is held as a retirement question, halting execution with exit code 2 [^evt-community-events-pr-62].
- **Race Condition Prevention**: Target cells are re-read immediately prior to execution, aborting the write operation if concurrent manual edits are detected [^evt-community-events-pr-62].

[^evt-community-events-pr-62]: https://github.com/aaif/community-events/pull/62
[^evt-community-events-pr-64]: https://github.com/aaif/community-events/pull/64
