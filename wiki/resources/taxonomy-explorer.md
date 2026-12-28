---
type: resource
title: Taxonomy Explorer
description: Zero-backend client portal and interactive term wizard supporting AAIF
  taxonomy browsing, schema validation, and term contribution workflows.
resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-09-28.md
tags:
- tooling
- taxonomy
- ui
- schema
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:17:55.230352+00:00'
sources:
- id: evt-ws-taxonomy-landscape-file-08869b59caf0-939e2496
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-09-28.md
  author: Junjie Bu
  last_modified: '2026-12-01T10:57:10-08:00'
- id: evt-ws-taxonomy-landscape-issue-114
  resource: https://github.com/aaif/ws-taxonomy-landscape/issues/114
  author: aksharprabhudesai
  last_modified: '2026-12-02T22:18:11+00:00'
---

# Overview
The Taxonomy Explorer is a client-side portal and term contribution wizard designed to facilitate interactive browsing, search, and authoring for the Agentic AI Foundation taxonomy repository.[^evt-ws-taxonomy-landscape-file-08869b59caf0-939e2496] Operating as a static zero-backend interface, it provides contributors with interactive schema validation, alias collision checking, and automated pull request generation scripts.[^evt-ws-taxonomy-landscape-issue-114]

# Architecture / Specification

## Data Layer and Interface Architecture
The Explorer architecture was refactored from legacy JavaScript object injection (`taxonomy/taxonomy-data.js` via `window.AAIF_TAXONOMY`) to direct HTTP `fetch` loading of canonical JSON structures (`taxonomy/taxonomy.json`).[^evt-ws-taxonomy-landscape-issue-114]

- **Taxonomy Browser**: Renders domain classifications, term definitions, working group ownership tags, and term relationships directly from the canonical JSON dataset.[^evt-ws-taxonomy-landscape-file-08869b59caf0-939e2496][^evt-ws-taxonomy-landscape-issue-114]
- **Term Wizard (`wizard.js`)**: An authoring component designed to construct valid taxonomy schema objects, check for alias and title collisions, validate reciprocal relationship fields (`relatedTerms` and `contrastsWith`), and produce formatted submission scripts.[^evt-ws-taxonomy-landscape-issue-114]

## Integration State and Known Technical Boundaries
Following the data schema migration under PR #79, continuous integration and main browser viewing functionality were restored, while the contribution wizard retained legacy data bindings:[^evt-ws-taxonomy-landscape-file-08869b59caf0-939e2496][^evt-ws-taxonomy-landscape-issue-114]
- **Stale Schema Bindings**: The wizard relied on global `window.AAIF_TAXONOMY` definitions and legacy file paths (`taxonomy-data.js`), resulting in 404 errors on direct edit fallbacks and empty term autocompletion lists.[^evt-ws-taxonomy-landscape-issue-114]
- **PR Generation Serialization**: Splicing routines and `create-pr.sh` generation logic emitted JS literals rather than valid JSON payloads compatible with `npm run check` test runners.[^evt-ws-taxonomy-landscape-issue-114]
- Remediation requires migrating `wizard.js` to dynamic JSON retrieval, updating Markdown documentation links, and serializing candidate entries strictly as valid JSON.[^evt-ws-taxonomy-landscape-issue-114]

# Lifecycle History
- **2026-09-28**: CI verification checks and Taxonomy Browser functionality restored after core build fixes.[^evt-ws-taxonomy-landscape-file-08869b59caf0-939e2496]
- **2026-09**: Term Wizard regression identified in Issue #114 following transition to `taxonomy.json` repository storage.[^evt-ws-taxonomy-landscape-issue-114]

# References
- [Taxonomy Contribution Guide](../guidelines/taxonomy-contribution-guide.md)
- [Taxonomy and Landscape Workstream](../working-groups/taxonomy-and-landscape.md)

[^evt-ws-taxonomy-landscape-file-08869b59caf0-939e2496]: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-09-28.md
[^evt-ws-taxonomy-landscape-issue-114]: https://github.com/aaif/ws-taxonomy-landscape/issues/114
