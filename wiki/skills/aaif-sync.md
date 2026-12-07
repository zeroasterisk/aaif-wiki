---
type: skill
title: AAIF Sync Skill
description: Procedural community operations skill synchronizing local AAIF chapter
  rosters, community registries, CRM directories, and Slack channels with strict drift
  and conflict verification.
resource: https://github.com/aaif/community-events/pull/68
tags:
- community-operations
- automation
- slack
- sync
- crm
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:37:40.536607+00:00'
sources:
- id: evt-community-events-pr-68
  resource: https://github.com/aaif/community-events/pull/68
  author: rparundekar
  last_modified: '2026-11-04T18:17:19+00:00'
---

# Overview
The `aaif-sync` skill is a procedural operations toolchain used by the [Community Event Operations](community-event-operations.md) suite to synchronize community rosters, intake pipelines, CRM databases, and Slack chapter communication rooms [^evt-community-events-pr-68]. The skill verifies cross-system consistency, identifies uninvited chapter organizers, and applies safe updates to community records [^evt-community-events-pr-68].

# Architecture / Specification

## Sync Reporting and Drift States
Execution status reporting in `sync.py` distinguishes between converged configurations and pending operations through explicit status flags [^evt-community-events-pr-68]:
- `DRIFT`: Assigned when non-error executions detect actionable changes requiring `--write` or `re-run --write` flags [^evt-community-events-pr-68].
- `needs review`: Assigned to open anomalies and unresolvable findings that do not alter the process exit code [^evt-community-events-pr-68].
- `WROTE`: Retained for completed updates [^evt-community-events-pr-68].
- `PARTIAL`: Flags incomplete runs where only a subset of targets were modified [^evt-community-events-pr-68].

## Conflict Isolation and Slack Provisioning
In `invite_organizers.py`, invitation workflows enforce strict conflict resolution safeguards prior to dispatching room additions [^evt-community-events-pr-68]:
- **Account Disambiguation:** Organizers associated with multiple active Slack accounts or conflicting intake rows are placed in a held state and omitted from invitations [^evt-community-events-pr-68].
- **Account Lifetime Resolution:** Stale column identifiers are invalidated, while deactivated profile lookups yield precedence to confirmed live identifiers [^evt-community-events-pr-68].
- **Non-Destructive Identity Resolution:** Identity matching scripts execute with `--suggest` enabled, preventing unvalidated automated writes to directory databases [^evt-community-events-pr-68].

# Lifecycle History
- **PR #68**: Corrected false in-sync status reporting by introducing `DRIFT` and `needs review` states, added conflict holding for multi-account Slack users, and enforced non-destructive identity suggestions [^evt-community-events-pr-68].

# References
- [Community Event Operations](community-event-operations.md)
- [Audit Slack Skill](aaif-audit-slack.md)

[^evt-community-events-pr-68]: https://github.com/aaif/community-events/pull/68
