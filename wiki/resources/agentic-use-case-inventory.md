---
type: resource
title: Agentic Use Case Inventory
description: Empirical catalog of production agentic workflows categorized across
  horizontal, engineering, and industry domains with strict evidentiary standards.
resource: https://github.com/aaif/wg-workflows-and-process-integration/issues/59
tags:
- use-cases
- workflows
- inventory
- evidence
- catalog
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:50:30.013695+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-issue-59
  resource: https://github.com/aaif/wg-workflows-and-process-integration/issues/59
  author: jodeev
  last_modified: '2026-10-29T15:34:57+00:00'
---

# Overview
The Agentic Use Case Inventory is an empirical catalog maintained by the [Workflows and Process Integration Working Group](../working-groups/workflows-and-process-integration.md) documenting verified production deployments of agentic workflows across horizontal, engineering, and industry verticals[^evt-wg-workflows-and-process-integration-issue-59]. The inventory enforces an evidentiary standard requiring every listed use case to cite at least one verified, publicly accessible production citation with an associated publication or retrieval date[^evt-wg-workflows-and-process-integration-issue-59].

# Architecture / Specification
The inventory couples domain classifications with ongoing evidentiary maintenance workflows[^evt-wg-workflows-and-process-integration-issue-59]:
- **Evidentiary Standard**: Each entry records citations, retrieval dates, and deployment verification within the catalog's Notes column[^evt-wg-workflows-and-process-integration-issue-59].
- **Automated Link Verification**: To address link rot and ephemeral vendor announcements, maintenance workflows employ automated URL resolution checks classifying targets as live, redirected, timed out, 404, or bot-blocked[^evt-wg-workflows-and-process-integration-issue-59].
- **Content Verification**: The maintenance roadmap includes automated checks comparing live content against stored snapshots, content hashes, or LLM-assisted verification to confirm that resolving URLs continue to support specific deployment claims[^evt-wg-workflows-and-process-integration-issue-59].

# References
- Workflows and Process Integration WG Issue #59: https://github.com/aaif/wg-workflows-and-process-integration/issues/59 [^evt-wg-workflows-and-process-integration-issue-59]

[^evt-wg-workflows-and-process-integration-issue-59]: https://github.com/aaif/wg-workflows-and-process-integration/issues/59
