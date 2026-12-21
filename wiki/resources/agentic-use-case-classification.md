---
type: resource
title: Agentic Use Case Classification Schema
description: Analytical schema defining classification dimensions and supporting attributes
  for categorizing real-world agentic workflows.
resource: https://github.com/aaif/wg-workflows-and-process-integration/issues/58
tags:
- workflows
- use-cases
- classification
- schema
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:02:12.692627+00:00'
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
The Agentic Use Case Classification Schema is an analytical framework maintained by the Workflows and Process Integration Working Group to categorize production agentic workflows across structural and operational dimensions.[^evt-wg-workflows-and-process-integration-issue-58][^evt-wg-workflows-and-process-integration-issue-60]

# Architecture / Specification
The schema standardizes workflow classification across core dimensions including trigger mechanisms, human-in-the-loop interaction models, agent topology, and orchestration styles, paired with operational metadata fields to characterize production implementations.[^evt-wg-workflows-and-process-integration-issue-58][^evt-wg-workflows-and-process-integration-issue-60]

# Lifecycle History
Active discussions within the working group include proposals to adjust schema terminology and scope:
- Issue #58 proposes renaming the "Workflow Pattern" and "HITL Pattern" dimensions to "Workflow Shape" and "HITL Shape" to avoid confusion with reference architecture patterns.[^evt-wg-workflows-and-process-integration-issue-58]
- Issue #60 proposes adding an explicit "Boundary" dimension (spanning same team, across teams, and across companies) to classify workflow handoffs and authorization boundaries.[^evt-wg-workflows-and-process-integration-issue-60]

# References
[^evt-wg-workflows-and-process-integration-issue-58]: AAIF WG Workflows and Process Integration Issue #58 (https://github.com/aaif/wg-workflows-and-process-integration/issues/58)
[^evt-wg-workflows-and-process-integration-issue-60]: AAIF WG Workflows and Process Integration Issue #60 (https://github.com/aaif/wg-workflows-and-process-integration/issues/60)
