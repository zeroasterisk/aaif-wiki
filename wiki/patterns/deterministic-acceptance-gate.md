---
type: pattern
title: Deterministic Acceptance Gate
description: Workflow governance pattern evaluating candidate agent outputs against
  explicit, reproducible checks and scope rules rather than model self-assessment.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/patterns/deterministic-acceptance-gate.md
tags:
- patterns
- evaluation
- governance
- remediation
- workflows
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:24:53.074107+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-970f1ea4eefc-f3be8658
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/patterns/deterministic-acceptance-gate.md
  author: Mario Zagar
  last_modified: '2026-08-28T22:42:47-04:00'
- id: evt-wg-workflows-and-process-integration-file-7443f6b14b82-702c4424
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/README.md
  author: Mario Zagar
  last_modified: '2026-08-28T22:42:47-04:00'
---

# Overview
The Deterministic Acceptance Gate is a workflow governance pattern that evaluates whether an agent's candidate output may advance using explicit, repeatable checks rather than relying on model self-assessment.[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-f3be8658] It ensures that probabilistic agents cannot validate their own work, protecting workflows from confident but erroneous self-certifications.[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-f3be8658] A passing gate provides concrete evidence for declared acceptance and scope conditions without making general assertions of correctness beyond those checks.[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-f3be8658]

# Architecture / Specification
The pattern is composed in architectures such as [Bounded Autonomous Remediation](../architectures/bounded-autonomous-remediation.md) to govern candidate progression between execution attempts.[^evt-wg-workflows-and-process-integration-file-7443f6b14b82-702c4424]

## Operational Flow
1. An agent produces a candidate result bounded by declared scope constraints (e.g., target resource, change class, permitted tools, external effect limits).[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-f3be8658]
2. The gate evaluates the candidate against explicit, reproducible criteria (such as automated tests, schema validations, or policy rules) and verifies scope compliance.[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-f3be8658]
3. If accepted and scope-valid, acceptance evidence is bound to the evaluated candidate's exact version or digest and stored in an evidence store.[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-f3be8658]
4. If the check fails or scope validation fails, the result is returned to the enclosing workflow control to manage retries, escalation, or termination.[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-f3be8658]

## Invariants
- Acceptance criteria must be declared before candidate result evaluation begins.[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-f3be8658]
- The gate operates independently of the agent or model generating the candidate.[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-f3be8658]
- Acceptance evidence must be bound to the exact candidate version or digest evaluated.[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-f3be8658]
- Scope validation failures override passed technical checks.[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-f3be8658]
- Failed, unavailable, or ambiguous check results must fail closed and never count as acceptance.[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-f3be8658]

Related patterns include the [Bounded Convergence Loop](bounded-convergence-loop.md) and the [Proposal/Execution Split](proposal-execution-split.md).

# References
- [AAIF Workflows & Process Integration WG - Deterministic Acceptance Gate](https://github.com/aaif/wg-workflows-and-process-integration)[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-f3be8658]

[^evt-wg-workflows-and-process-integration-file-7443f6b14b82-702c4424]: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/README.md
[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-f3be8658]: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/patterns/deterministic-acceptance-gate.md
