---
type: architecture
title: Bounded Autonomous Remediation Reference Architecture
description: Job-oriented reference architecture resolving bounded operational business
  tasks through iterative agent activities and deterministic acceptance gates.
resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/49
tags:
- architecture
- remediation
- workflows
- reference-architecture
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:50:42.944326+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-pr-49
  resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/49
  author: mzagar
  last_modified: '2026-10-09T11:27:17+00:00'
---

# Overview

The Bounded Autonomous Remediation reference architecture specifies a job-oriented workflow design for safely diagnosing and resolving operational failures within predefined boundaries without human intervention in the critical execution path[^evt-wg-workflows-and-process-integration-pr-49]. The architecture admits a specific operational business task and executes remediation attempts through discrete, measurable workflow activities[^evt-wg-workflows-and-process-integration-pr-49].

# Architecture / Specification

### Terminology Alignment

The architecture maintains a formal separation between business problems and workflow subunits[^evt-wg-workflows-and-process-integration-pr-49]:
- **Business Task**: The bounded operational problem, incident, or work item admitted to and processed by a remediation run[^evt-wg-workflows-and-process-integration-pr-49].
- **Activity**: A modular workflow execution subunit with defined inputs, outputs, and lifecycle invariants[^evt-wg-workflows-and-process-integration-pr-49] (see [Activity](../taxonomy/activity.md) and [Workflow Primitives](../taxonomy/workflow-primitives.md)).

### Core Invariants and Pattern Composition

Remediation runs compose bounded problem-solving with automated gates:
1. **Intake and Scope Evaluation**: Assesses the incoming business task to verify that required changes remain strictly within bounded service and credential permissions.
2. **Iterative Repair**: Uses a [Bounded Convergence Loop](../patterns/bounded-convergence-loop.md) to generate, apply, and test targeted patches across bounded activity attempts.
3. **Deterministic Acceptance**: Validates candidate remediations against explicit regression suites and health checks using a [Deterministic Acceptance Gate](../patterns/deterministic-acceptance-gate.md).
4. **Recovery and Containment**: If budget limits are exhausted or invariants fail, the run halts mutations and delegates escalation records to human operators.

# Lifecycle History

- In PR #49 of `wg-workflows-and-process-integration`, the working group clarified task and activity terminology across the architecture, reserving "business task" for the admitted operational problem and "activity" for discrete workflow subunits[^evt-wg-workflows-and-process-integration-pr-49].

[^evt-wg-workflows-and-process-integration-pr-49]: https://github.com/aaif/wg-workflows-and-process-integration/pull/49
