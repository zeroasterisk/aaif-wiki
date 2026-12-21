---
type: skill
title: aaif-sync
description: Unified operational automation pipeline orchestrating chapter data synchronization,
  CRM validation, organizer invites, and state drift reporting.
resource: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/README.md
tags:
- events
- operations
- skills
- sync
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:06:25.390430+00:00'
sources:
- id: evt-community-events-file-b33563055168-23a10754
  resource: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/README.md
  author: Rahul Parundekar
  last_modified: '2026-11-03T22:44:51-08:00'
- id: evt-community-events-pr-68
  resource: https://github.com/aaif/community-events/pull/68
  author: rparundekar
  last_modified: '2026-11-04T18:17:19+00:00'
---

# Overview
The `aaif-sync` skill is a comprehensive batch operations workflow that reconciles AAIF chapter directories, Google Drive folder hierarchies, CRM registries, Slack channels, and Luma event pages [^evt-community-events-file-b33563055168-23a10754]. Running as a multi-step audit and update pipeline, it evaluates discrepancies across community records, performs safe mutations when explicitly authorized with write flags, and compiles a unified status report detailing administrative state [^evt-community-events-file-b33563055168-23a10754][^evt-community-events-pr-68].

# Architecture / Specification
The synchronization pipeline coordinates multiple specialized operational routines under explicit outcome classifications [^evt-community-events-pr-68]:

- **Drift and State Reporting**: Steps resulting in exit code 0 that have outstanding changes requiring `--write` or `--re-run --write` are reported as `DRIFT` rather than erroneously marked in sync [^evt-community-events-pr-68]. Unresolved findings requiring manual operator decision-making are designated as `needs review`, leaving the exit status untouched, while successful mutations report `WROTE` and partial executions report `PARTIAL` [^evt-community-events-pr-68].
- **Organizer Invitation Safeguards**: In `invite_organizers.py`, individual organizer counts are decoupled from room invite tallies [^evt-community-events-pr-68]. Users holding multiple active Slack accounts or exhibiting conflicting reviewed records are placed on hold rather than automatically invited to prevent duplicate invitations or incorrect channel memberships [^evt-community-events-pr-68].
- **Identity Resolution**: Identity queries run with `--suggest` flags; inferred identity matches remain purely advisory suggestions and are never written automatically without review [^evt-community-events-pr-68]. Stale column identifiers and deactivated Slack lookups are explicitly suppressed in favor of active account IDs [^evt-community-events-pr-68].
- **CRM Reconciliation**: In `sync_crm.py`, rows present on chapter CRMs but absent from the central intake sheet are distinguished and flagged for review rather than erroneously discarded as test data [^evt-community-events-pr-68].

# Lifecycle History
The sync pipeline runs on a monthly cadence or upon explicit demand by community leads, typically taking 10 to 15 minutes to inspect global chapter infrastructure [^evt-community-events-file-b33563055168-23a10754]. Following PR #68, false "in sync" reports on unapplied modifications were eliminated, and multi-account organizers are safeguarded against unintended channel invitations [^evt-community-events-pr-68].

# References
- [PR #68: Stop report calling pending work in sync](https://github.com/aaif/community-events/pull/68) [^evt-community-events-pr-68]
- [Toolkit README](https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/README.md) [^evt-community-events-file-b33563055168-23a10754]

[^evt-community-events-file-b33563055168-23a10754]: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/README.md
[^evt-community-events-pr-68]: https://github.com/aaif/community-events/pull/68
