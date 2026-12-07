---
type: guideline
title: Taxonomy Contribution Guide
description: Contribution workflows, meeting-first submission criteria, schema validation
  rules, and culled term repository policies governing the AAIF taxonomy.
resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-09-28.md
tags:
- governance
- taxonomy
- guidelines
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:44:30.253617+00:00'
sources:
- id: evt-ws-taxonomy-landscape-file-08869b59caf0-939e2496
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-09-28.md
  author: Junjie Bu
  last_modified: '2026-12-01T10:57:10-08:00'
- id: evt-ws-taxonomy-landscape-file-52bb4d5679e5-c95843bf
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-12.md
  author: Junjie Bu
  last_modified: '2026-12-01T10:57:10-08:00'
- id: evt-ws-taxonomy-landscape-file-31f43c229316-28caca57
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-26.md
  author: Junjie Bu
  last_modified: '2026-12-01T10:57:10-08:00'
- id: evt-ws-taxonomy-landscape-file-046f0824f830-2264b94e
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-11-16.md
  author: Junjie Bu
  last_modified: '2026-12-01T10:57:10-08:00'
- id: evt-ws-taxonomy-landscape-pr-108
  resource: https://github.com/aaif/ws-taxonomy-landscape/pull/108
  author: julianna-ciq
  last_modified: '2026-12-01T14:41:56+00:00'
---

# Overview
The Taxonomy Contribution Guide establishes the operational intake rules, schema constraints, and pull request conventions governing term definitions in the [Taxonomy and Landscape Workstream](../working-groups/taxonomy-and-landscape.md). Contributors must secure meeting approval prior to opening pull requests, adhere to single-term granularity, and validate entries against the central JSON schema.

# Architecture / Specification
Contributions to the AAIF taxonomy follow strict editorial and technical standards:

- **Meeting-First Intake**: To mitigate unvetted or automated submissions, contributors must propose candidate terms during a workstream meeting and obtain initial consensus before opening pull requests on GitHub[^evt-ws-taxonomy-landscape-file-08869b59caf0-939e2496]. Pull requests opened without prior meeting approval are subject to closure or conversion to draft[^evt-ws-taxonomy-landscape-file-046f0824f830-2264b94e].
- **Granularity and Scoping**: Submissions must use single-term pull requests to prevent cross-domain review bottlenecks and ensure rapid cycle times[^evt-ws-taxonomy-landscape-file-08869b59caf0-939e2496]. Post-merge refinements must be submitted as distinct, lightweight pull requests rather than appending review comments to closed threads[^evt-ws-taxonomy-landscape-file-52bb4d5679e5-c95843bf].
- **JSON Data Architecture**: Taxonomy entries are maintained in structured JSON files validated declaratively with Zod, replacing legacy hand-parsed JavaScript validation tooling[^evt-ws-taxonomy-landscape-file-52bb4d5679e5-c95843bf].
- **Culled Term Repository Policy**: Terms marked as culled (`CULL`) from the universal taxonomy because they represent domain-specific vocabulary or standard pre-agentic terminology are stored in dedicated per-working-group JSON files (e.g., `taxonomy/wg-idt.json`) inside the central `ws-taxonomy-landscape` repository[^evt-ws-taxonomy-landscape-file-046f0824f830-2264b94e][^evt-ws-taxonomy-landscape-pr-108]. These culled terms are preserved for working group alignment but excluded from the public browser viewer[^evt-ws-taxonomy-landscape-file-046f0824f830-2264b94e].

# Lifecycle History
- **September 2026**: Instituted the meeting-first approval mandate in `CONTRIBUTING.md` and mandated single-term pull request granularity[^evt-ws-taxonomy-landscape-file-08869b59caf0-939e2496].
- **October 2026**: Migrated taxonomy definitions and test suites to consolidated JSON with declarative Zod validation[^evt-ws-taxonomy-landscape-file-52bb4d5679e5-c95843bf].
- **November 2026**: Established per-working-group JSON storage (`taxonomy/wg-*.json`) for internal retention of culled terms excluded from the public viewer[^evt-ws-taxonomy-landscape-file-046f0824f830-2264b94e].

[^evt-ws-taxonomy-landscape-file-046f0824f830-2264b94e]: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-11-16.md
[^evt-ws-taxonomy-landscape-file-08869b59caf0-939e2496]: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-09-28.md
[^evt-ws-taxonomy-landscape-file-52bb4d5679e5-c95843bf]: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-12.md
[^evt-ws-taxonomy-landscape-pr-108]: https://github.com/aaif/ws-taxonomy-landscape/pull/108
