---
type: skill
title: AAIF Sync
description: Operational automation skill orchestrating the AAIF community sync pipeline,
  chapter roster validation, and multi-page reporting.
resource: https://github.com/aaif/community-events/pull/62
tags:
- community
- operations
- pipeline
- automation
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:53:13.937583+00:00'
sources:
- id: evt-community-events-pr-62
  resource: https://github.com/aaif/community-events/pull/62
  author: rparundekar
  last_modified: '2026-11-02T07:31:04+00:00'
- id: evt-community-events-pr-63
  resource: https://github.com/aaif/community-events/pull/63
  author: rparundekar
  last_modified: '2026-11-02T07:03:54+00:00'
---

# Overview

The AAIF Sync skill orchestrates the multi-step community operations pipeline, reconciling chapter rosters, member records, and event tracker data across Foundation repositories and Google Workspace assets.[^evt-community-events-pr-62] It generates unified multi-page audit and reporting dashboards while enforcing strict organizer qualification criteria and credentialed write gates.[^evt-community-events-pr-62][^evt-community-events-pr-63]

# Architecture / Specification

## Pipeline Execution and Multi-Page Reporting

The pipeline coordination script (`sync.py`) compiles an ordered page registry (`run_pages`) spanning six canonical reports: the master run summary (`report.html`), chapter coverage, community activity, topic distribution, member statistics, and the Slack workspace audit.[^evt-community-events-pr-63] Navigation state is propagated to report generation engines via the `AAIF_REPORT_NAV` environment variable and serialized into `run.json`.[^evt-community-events-pr-63]

Report rendering adheres to Foundation styling standards via `report_style.page()`, which injects a sticky navigation bar highlighting sibling HTML reports while dropping external or malformed references.[^evt-community-events-pr-63] When rebuilding historical reports, `render_report.py` reads persisted records from `run.json` and filters navigation links to successfully emitted artifacts, suppressing broken links for aborted execution stages.[^evt-community-events-pr-63]

## Chapter Directory and Intake Reconciliation

Chapter listing updates executed by `sync_crm.py` and `sync_chapters.py` enforce strict organizer qualification rules:

- **Accepted Organizer Constraint**: Recommendations to provision chapter folders via [aaif-create-chapter](../skills/aaif-create-chapter.md) are restricted to municipalities with verified accepted organizers, ignoring intake entries for speakers, hosts, or general operations staff.[^evt-community-events-pr-62]
- **Gated Organizer Removals**: Name removals from chapter records cannot be executed by default automation runs. Proposed organizer deletions require human verification followed by explicit invocation of `sync_chapters.py --write --apply-removals` to prevent unauthorized deletions triggered by unverified public intake submissions.[^evt-community-events-pr-62]
- **Concurrency Safeguards**: Roster cells slated for updates are re-read immediately prior to write execution; any detected manual modification triggers an immediate abort to preserve manual edits.[^evt-community-events-pr-62]

# Lifecycle History

The sync toolchain was updated in November 2026 to introduce cross-report top navigation bars and mandate human-in-the-loop validation for organizer roster removals.[^evt-community-events-pr-62][^evt-community-events-pr-63]

# References

- [Community Event Operations](../skills/community-event-operations.md)
- [AAIF Create Chapter](../skills/aaif-create-chapter.md)
- [AAIF Clean Data](../skills/aaif-clean-data.md)

[^evt-community-events-pr-62]: https://github.com/aaif/community-events/pull/62
[^evt-community-events-pr-63]: https://github.com/aaif/community-events/pull/63
