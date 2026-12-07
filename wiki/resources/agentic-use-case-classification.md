---
type: resource
title: Agentic Use Case Classification Schema
description: Analytical schema defining structural classification dimensions and descriptive
  fields evaluating production agentic deployments.
resource: https://github.com/aaif/wg-workflows-and-process-integration/issues/58
tags:
- workflows
- use-cases
- schema
- classification
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:29:24.205589+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-issue-58
  resource: https://github.com/aaif/wg-workflows-and-process-integration/issues/58
  author: jodeev
  last_modified: '2026-10-29T15:37:04+00:00'
- id: evt-wg-workflows-and-process-integration-issue-60
  resource: https://github.com/aaif/wg-workflows-and-process-integration/issues/60
  author: mluciano-sbai
  last_modified: '2026-10-30T20:12:06+00:00'
---

# Overview
The Agentic Use Case Classification Schema provides an objective structural framework developed by the Workflows and Process Integration Working Group to analyze and categorize production AI agent deployments.[^evt-wg-workflows-and-process-integration-issue-58][^evt-wg-workflows-and-process-integration-issue-60] It establishes multi-dimensional criteria to classify agent autonomy, human oversight, task topology, and system boundaries.[^evt-wg-workflows-and-process-integration-issue-58][^evt-wg-workflows-and-process-integration-issue-60]

# Architecture / Specification
The schema classifies entries in the [Agentic Use Case Inventory](agentic-use-case-inventory.md) across standard dimensions. Active proposals refine these classifications to avoid terminology conflicts and capture cross-boundary handoffs:[^evt-wg-workflows-and-process-integration-issue-58][^evt-wg-workflows-and-process-integration-issue-60]
- **Shape vs. Pattern Disambiguation**: Proposes renaming "Workflow Pattern" and "HITL Pattern" dimensions to "Workflow Shape" and "HITL Shape" to prevent terminology conflation with the Reference Architecture workstream's primitive and pattern definitions.[^evt-wg-workflows-and-process-integration-issue-58]
- **Boundary Dimension**: Proposes adding a "Boundary" structural dimension categorizing output handoffs as `Same team`, `Across teams`, or `Across companies` to reflect differing routing, governance, and approval requirements.[^evt-wg-workflows-and-process-integration-issue-60]

# References
- [Agentic Use Case Inventory](agentic-use-case-inventory.md)
- [Workflows and Process Integration Working Group](../working-groups/workflows-and-process-integration.md)

[^evt-wg-workflows-and-process-integration-issue-58]: https://github.com/aaif/wg-workflows-and-process-integration/issues/58
[^evt-wg-workflows-and-process-integration-issue-60]: https://github.com/aaif/wg-workflows-and-process-integration/issues/60
