---
type: taxonomy
title: Activity
description: A single, bounded task with defined inputs and outputs tracked within
  an agentic workflow, merged into agent step in central taxonomy.
resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-26.md
tags:
- taxonomy
- workflows
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:44:30.253617+00:00'
sources:
- id: evt-ws-taxonomy-landscape-file-31f43c229316-28caca57
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-26.md
  author: Junjie Bu
  last_modified: '2026-12-01T10:57:10-08:00'
- id: evt-ws-taxonomy-landscape-file-046f0824f830-2264b94e
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-11-16.md
  author: Junjie Bu
  last_modified: '2026-12-01T10:57:10-08:00'
---

# Overview
An activity is a bounded unit of work with explicit inputs, execution logic, and outputs tracked within a broader agentic process. Originally proposed under the [Workflows and Process Integration Working Group](../working-groups/workflows-and-process-integration.md), the concept represents discrete operations conducted either autonomously by an agent or through external tool invocations.

# Architecture / Specification
In agentic architectures, activities structure task execution:

- **Execution Bounds**: Encapsulates a distinct operational step with validated preconditions and verifiable exit criteria.
- **Workflow Context**: Distinguishes between autonomous agent reasoning loops and deterministic external service executions.
- **Taxonomy Placement**: During workstream triage, general distributed workflow terms whose definitions matched pre-agentic computing were culled from the universal central taxonomy to be defined within local working-group documentation[^evt-ws-taxonomy-landscape-file-31f43c229316-28caca57]. In subsequent harmonization, `activity` and `action` were merged into the canonical concept of `agent step` (aliased to `step`)[^evt-ws-taxonomy-landscape-file-046f0824f830-2264b94e].

# Lifecycle History
- **October 2026**: Culled from the universal central taxonomy by workstream vote to allow local definition within Workflows and Process Integration reference architectures[^evt-ws-taxonomy-landscape-file-31f43c229316-28caca57].
- **November 2026**: Harmonized alongside `action` and marked as merged into `agent step` (aliased to `step`) during final spreadsheet triage[^evt-ws-taxonomy-landscape-file-046f0824f830-2264b94e].

[^evt-ws-taxonomy-landscape-file-046f0824f830-2264b94e]: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-11-16.md
[^evt-ws-taxonomy-landscape-file-31f43c229316-28caca57]: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-26.md
