---
type: resource
title: Agentic Use Case Inventory
description: Curated empirical catalog of production agentic workflows classified
  across structural activity, coordination patterns, and governance boundaries.
resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/51
tags:
- workflow
- use-case
- inventory
- empirical
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:05:19.975114+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-pr-51
  resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/51
  author: GeeksikhSecurity
  last_modified: '2026-09-24T05:16:44+00:00'
---

# Overview
The Agentic Use Case Inventory is an empirical catalog maintained by the Workflows and Process Integration Working Group documenting real-world production agent implementations [^evt-wg-workflows-and-process-integration-pr-51]. Workflows are classified against standard structural dimensions, including trigger type, coordination pattern, human oversight model, and lifecycle patterns.

# SDLC and Engineering Workflows
Among software development lifecycle (SDLC) use cases, the inventory catalogs:
- **Upstream SDK Release Impact Analysis**: Sourced from the MCP Inspector `sdk-watch.yml` workflow, this pipeline executes automated impact analysis of upstream SDK dependency releases [^evt-wg-workflows-and-process-integration-pr-51].
  - *Trigger*: Scheduled (nightly cron).
  - *Coordination*: Single-agent, orchestrated within a deterministic pipeline.
  - *HITL Pattern*: None within execution (the generated report is an informational comment; upgrade adoption decisions occur out-of-band).
  - *Execution Isolation*: Enforces `../patterns/proposal-execution-split.md` via GitHub Actions job-level permissions rather than runtime gates. Analysis runs in a read-only job granted strictly read-only tools (`Read`, `Grep`, `Glob`) without shell or network write capabilities, while upstream text is treated as untrusted input. The final payload is credential-scanned before handoff to an isolated write-scoped publishing job.
  - *Workflow Pattern*: Sequential pipeline (sweep, fetch, analyze, scan, post).

# Related Concepts
- `../resources/agentic-use-case-classification.md`
- `../patterns/proposal-execution-split.md`
- `../working-groups/workflows-and-process-integration.md`

[^evt-wg-workflows-and-process-integration-pr-51]: https://github.com/aaif/wg-workflows-and-process-integration/pull/51
