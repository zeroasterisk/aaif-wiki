---
type: pattern
title: Deterministic Acceptance Gate
description: Workflow governance pattern evaluating candidate agent outputs against
  explicit, reproducible checks and scope rules rather than model self-assessment.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/patterns/deterministic-acceptance-gate.md
tags:
- workflows
- patterns
- validation
- governance
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:54:28.807039+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/patterns/deterministic-acceptance-gate.md
  author: Mario Zagar
  last_modified: '2026-11-05T08:39:35-08:00'
---

# Overview

The Deterministic Acceptance Gate pattern provides objective, automated verification for whether an agent's candidate output is fit to advance within a workflow[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677]. It prevents the failure mode where a probabilistic model confidently and incorrectly self-evaluates its own work[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677].

Verification relies on repeatable criteria—such as automated unit test suites, integration contracts, schema validators, or static policy engines. In addition to technical correctness, the gate verifies that the changes adhere to the declared operational scope of the business task[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677].

# Architecture / Specification

The gate operates as a standalone step within the workflow execution engine[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677]:
- **Input:** Evaluates candidate artifacts alongside the pre-declared task scope (allowed resource targets, permitted mutation classes, tool boundaries)[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677].
- **Evaluation:** Executes deterministic checks in an isolated environment.
- **Output Binding:** Emits an evidence record cryptographically or structurally bound to the evaluated artifact version/digest[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677].

### Invariants
- Acceptance criteria and scope constraints are defined prior to evaluation[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677].
- The evaluation engine operates independently from the generating agent[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677].
- Passing technical checks is insufficient if policy or boundary scope validation fails[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677].
- Fails closed: an ambiguous, timed-out, or unavailable gate execution never constitutes an acceptance[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677].

# References

- [Bounded Convergence Loop](bounded-convergence-loop.md)
- [Bounded Autonomous Remediation](../architectures/bounded-autonomous-remediation.md)
- [Proposal/Execution Split](proposal-execution-split.md)

[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677]: Pattern: Deterministic Acceptance Gate.
