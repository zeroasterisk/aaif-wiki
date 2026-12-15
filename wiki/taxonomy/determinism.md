---
type: taxonomy
title: Determinism
description: Proposed workflow taxonomy property defining reproducible execution behavior
  across specific architectural layers, including control flow, execution state, and
  individual activities.
resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/40
tags:
- taxonomy
- determinism
- control-flow
- workflows
- execution
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:10:21.150239+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-pr-40
  resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/40
  author: chaksaray
  last_modified: '2026-09-08T17:48:26+00:00'
---

# Overview
Determinism in agentic workflows is an architectural execution property defining reproducible behavior across specific layers rather than evaluating a composite workflow as a single monolithic unit.[^evt-wg-workflows-and-process-integration-pr-40] Under this layered model, a workflow may maintain deterministic [control flow](../taxonomy/workflow-primitives.md) while coordinating probabilistic, non-deterministic [activities](../taxonomy/activity.md) without operational contradiction.[^evt-wg-workflows-and-process-integration-pr-40]

# Architecture / Specification
The taxonomy proposal distinguishes determinism across three distinct execution layers:[^evt-wg-workflows-and-process-integration-pr-40]
- **Control Flow**: The sequencing, branching, and routing logic across execution steps, which remains agnostic to whether sequencing rules are fixed at compile time or evaluated dynamically by an agent.[^evt-wg-workflows-and-process-integration-pr-40]
- **Workflow Execution**: The lifecycle state transitions and plan progression from initiation to completion, wherein mid-execution replanning or retries remain part of a continuous execution identity rather than spawning a new execution.[^evt-wg-workflows-and-process-integration-pr-40]
- **Activity**: Individual task execution units, where probabilistic foundation model invocations introduce non-determinism at the task level while orchestration logic remains invariant.[^evt-wg-workflows-and-process-integration-pr-40]

The definition deliberately avoids prescribing specific scoring models or measurement rubrics, serving as an architectural boundary classification rather than a quantitative score.[^evt-wg-workflows-and-process-integration-pr-40]

# Lifecycle History
Determinism was proposed as a refined taxonomy term in pull request #40 within the [Workflows and Process Integration Working Group](../working-groups/workflows-and-process-integration.md) to decouple whole-workflow constraints from LLM-driven activities.[^evt-wg-workflows-and-process-integration-pr-40] Because the proposal remains unmerged, the term is classified with draft status pending reconciliation across related workstreams.[^evt-wg-workflows-and-process-integration-pr-40]

[^evt-wg-workflows-and-process-integration-pr-40]: https://github.com/aaif/wg-workflows-and-process-integration/pull/40
