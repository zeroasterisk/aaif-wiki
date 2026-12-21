---
type: taxonomy
title: Activity
description: A single bounded task with defined inputs and outputs, culled from universal
  taxonomy and merged into agent step.
resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-26.md
tags:
- taxonomy
- workflows
- deprecated
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:15:37.870199+00:00'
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
An activity is a single, bounded task with defined inputs and outputs that can be tracked to completion within a workflow[^evt-ws-taxonomy-landscape-file-31f43c229316-28caca57]. In the Agentic AI Foundation taxonomy, the term has been deprecated and culled from the universal vocabulary because it replicates standard pre-agentic distributed workflow concepts, with its agentic execution semantics consolidated into `agent step`[^evt-ws-taxonomy-landscape-file-31f43c229316-28caca57][^evt-ws-taxonomy-landscape-file-046f0824f830-2264b94e].

# Architecture / Specification
The culling and consolidation of `activity` reflects the foundation's taxonomy scoping boundaries:

- **Standard Distributed Computing Terminology**: The general concept of an activity is established in traditional orchestration and workflow engines without agent-specific distinctions, warranting exclusion from the central agentic vocabulary[^evt-ws-taxonomy-landscape-file-31f43c229316-28caca57].
- **Local Definition Allowance**: The [Workflows and Process Integration Working Group](../working-groups/workflows-and-process-integration.md) retains the ability to define and document activity locally within its domain reference architectures[^evt-ws-taxonomy-landscape-file-31f43c229316-28caca57].
- **Consolidation into Agent Step**: Where activity denotes an iteration or execution unit in an autonomous loop, the Taxonomy workstream merged the concept alongside `action` into the canonical concept `agent step` (aliased to `step`)[^evt-ws-taxonomy-landscape-file-046f0824f830-2264b94e].

# Lifecycle History
On 2026-10-26, the Taxonomy and Landscape workstream voted to cull `activity` along with six other general workflow terms from the central taxonomy, delegating local usage to the Workflows working group[^evt-ws-taxonomy-landscape-file-31f43c229316-28caca57]. On 2026-11-16, the workstream reconciled remaining workflow primitives and marked `activity` as merged into `agent step`[^evt-ws-taxonomy-landscape-file-046f0824f830-2264b94e].

# References
- [Workflow](../taxonomy/workflow.md)
- [Workflow Primitives](../taxonomy/workflow-primitives.md)
- [Workflows and Process Integration Working Group](../working-groups/workflows-and-process-integration.md)
- [Taxonomy and Landscape Workstream](../working-groups/taxonomy-and-landscape.md)

[^evt-ws-taxonomy-landscape-file-046f0824f830-2264b94e]: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-11-16.md
[^evt-ws-taxonomy-landscape-file-31f43c229316-28caca57]: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-26.md
