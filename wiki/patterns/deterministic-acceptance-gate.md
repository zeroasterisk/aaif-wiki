---
type: pattern
title: Deterministic Acceptance Gate
description: Workflow governance pattern evaluating candidate agent outputs against
  explicit, reproducible checks and scope rules rather than model self-assessment.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/patterns/deterministic-acceptance-gate.md
tags:
- workflows
- governance
- evaluation
- acceptance-gate
- reference-architectures
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:31:43.911070+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/patterns/deterministic-acceptance-gate.md
  author: Mario Zagar
  last_modified: '2026-11-05T08:39:35-08:00'
---

# Overview
The Deterministic Acceptance Gate pattern evaluates candidate agent results against declared, repeatable criteria—such as unit tests, schema validators, contract checks, or policy rules—before allowing a workflow to advance [^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677]. It prevents agentic workflows from relying on model self-assessment, which is prone to confident but invalid assertions of correctness [^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677].

This pattern is typically utilized in autonomous execution workflows such as [Bounded Autonomous Remediation](../architectures/bounded-autonomous-remediation.md) and pairs with [Bounded Convergence Loop](bounded-convergence-loop.md) and [Proposal/Execution Split](proposal-execution-split.md) [^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677].

# Architecture / Specification
The pattern isolates candidate evaluation from the agent or model generating the candidate artifact [^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677]. A candidate result accompanied by its declared business scope is submitted to an independent deterministic evaluator. Only when the artifact is both accepted by the checks and validated within scope boundaries is acceptance evidence recorded; otherwise, gate results are returned to enclosing workflow control logic [^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677].

Key implementation invariants include [^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677]:
- Acceptance criteria must be declared prior to candidate evaluation.
- The gate evaluator operates independently of the model or agent producing the candidate result.
- Acceptance evidence is cryptographically or uniquely bound to the specific candidate version or digest evaluated.
- A passing technical check remains invalid if policy or scope verification fails.
- Failed, ambiguous, or unavailable gate evaluations fail closed and never default to acceptance.
- The enclosing workflow captures check inputs, outcomes, and resultant control-flow decisions.
- Evaluator authority is strictly limited to its declared contract; higher-impact actions require independent authorization controls.

# Lifecycle History
Authored and merged within the Workflows and Process Integration Working Group under reference architecture patterns [^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677].

[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-4c010677]: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/patterns/deterministic-acceptance-gate.md
