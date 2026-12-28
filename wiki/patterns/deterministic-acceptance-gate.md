---
type: pattern
title: Deterministic Acceptance Gate
description: Workflow governance pattern evaluating candidate agent outputs against
  explicit, reproducible checks and declared scope constraints rather than model self-assessment.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/patterns/deterministic-acceptance-gate.md
tags:
- pattern
- verification
- deterministic-gate
- workflow
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:08:56.389359+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/patterns/deterministic-acceptance-gate.md
  author: Mario Zagar
  last_modified: '2026-11-05T08:39:35-08:00'
---

# Overview

The Deterministic Acceptance Gate is a workflow pattern that determines whether a candidate agent result is acceptable to advance using explicit, reproducible validation checks rather than model self-evaluation.[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677]

Letting an agent assess its own output exposes systems to confident hallucinations and unverified changes. The deterministic acceptance gate evaluates the candidate result against predefined tests, schemas, contracts, or static policy rules, ensuring both technical validity and adherence to the task's declared operational scope.[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677]

# Architecture / Specification

### Invariants

- **Predeclared Criteria:** Acceptance criteria and scope constraints are established before the candidate result is generated and evaluated.[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677]
- **Model Independence:** The gate logic executes independently of the model or agent that produced the candidate payload.[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677]
- **Immutable Evidence Binding:** Acceptance records bind cryptographically or uniquely to the exact candidate version or digest evaluated.[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677]
- **Dual Validation (Criteria and Scope):** Passing technical checks is insufficient if the change violates declared scope boundaries (e.g. modified files, resource limits, or unauthorized APIs).[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677]
- **Fail-Closed Semantics:** Any failed, ambiguous, or timed-out evaluation is treated as a rejection.[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677]

# Lifecycle History

- Merged by the Workflows and Process Integration Working Group as a foundational pattern supporting [Bounded Autonomous Remediation](../architectures/bounded-autonomous-remediation.md).[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677]

# References

- [Bounded Autonomous Remediation](../architectures/bounded-autonomous-remediation.md)
- [Bounded Convergence Loop](bounded-convergence-loop.md)
- [Proposal/Execution Split](proposal-execution-split.md)

[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677]: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/patterns/deterministic-acceptance-gate.md
