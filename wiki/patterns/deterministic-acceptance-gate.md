---
type: pattern
title: Deterministic Acceptance Gate
description: Workflow governance pattern evaluating candidate agent outputs against
  explicit, reproducible checks and scope rules rather than model self-assessment.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/patterns/deterministic-acceptance-gate.md
tags:
- patterns
- governance
- validation
- workflows
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T09:52:23.798103+00:00'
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
The Deterministic Acceptance Gate is a workflow pattern that determines whether candidate agent outputs may advance based on repeatable, programmatic checks rather than probabilistic self-assessment[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-f3be8658]. The gate validates that a result satisfies both declared functional criteria and explicit task scope bounds before permitting downstream workflow effects[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-f3be8658].

# Architecture / Specification
The gate enforces core verification invariants across candidate artifacts[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-f3be8658]:
- **Pre-declared Criteria**: Acceptance rules, unit tests, schema validators, or policy constraints must be established before candidate evaluation begins[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-f3be8658].
- **Independent Evaluator**: The evaluator operates outside the model context to prevent model hallucination or confident false affirmations from influencing acceptance[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-f3be8658].
- **Dual Scope and Acceptance Check**: A result that passes technical tests but modifies resources outside the declared scope is rejected[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-f3be8658].
- **Evidence Binding**: Validation results and cryptographic digests are permanently bound to the exact candidate version evaluated[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-f3be8658].
- **Fail-Closed Semantics**: Ambiguous, incomplete, or failing checks immediately halt execution or trigger workflow remediation without assuming permission[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-f3be8658].

The gate is commonly composed within [Bounded Autonomous Remediation](../architectures/bounded-autonomous-remediation.md) alongside [Bounded Convergence Loop](bounded-convergence-loop.md) and [Proposal/Execution Split](proposal-execution-split.md)[^evt-wg-workflows-and-process-integration-file-7443f6b14b82-702c4424][^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-f3be8658].

[^evt-wg-workflows-and-process-integration-file-7443f6b14b82-702c4424]: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/README.md
[^evt-wg-workflows-and-process-integration-file-970f1ea4eefc-f3be8658]: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/patterns/deterministic-acceptance-gate.md
