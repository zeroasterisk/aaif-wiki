---
type: guideline
title: Reference Architecture Use-Case Validation Guide
description: Evaluation guide and classification framework defining criteria to validate
  reference architectures against real-world use cases.
resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/35
tags:
- guidelines
- reference-architecture
- validation
- workflows
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:29:59.760789+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-pr-35
  resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/35
  author: mzagar
  last_modified: '2026-09-15T20:19:55+00:00'
- id: evt-wg-workflows-and-process-integration-file-cd94574f9d34-a7acfb30
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/AGENTS.md
  author: Mario Zagar
  last_modified: '2026-09-15T16:19:55-04:00'
---

# Overview

The Reference Architecture Use-Case Validation Guide establishes a systematic process for testing reference architectures against production use cases[^evt-wg-workflows-and-process-integration-pr-35]. It provides evaluation criteria to assess architectural fit while preventing domain-specific scenarios from being mistaken for generic reference architecture definitions[^evt-wg-workflows-and-process-integration-file-cd94574f9d34-a7acfb30].

# Architecture / Specification

## Validation Classification States
Use-case evaluations categorize architectural fit under four standardized states[^evt-wg-workflows-and-process-integration-pr-35]:
- **Validated:** The use case demonstrates all invariants, boundary conditions, and pattern interactions defined by the reference architecture.
- **Partial:** The use case satisfies primary architectural patterns but omits specific boundary guarantees or requires distinct authority mechanisms.
- **No fit:** The operational requirements, failure modes, or trust boundaries conflict with the core guarantees of the architecture.
- **Candidate:** An unverified use case proposed for benchmarking and analysis prior to formal validation.

## Authoring and Review Rules
Contributors validating architectures must adhere to foundational rules[^evt-wg-workflows-and-process-integration-file-cd94574f9d34-a7acfb30]:
- Ground assessments strictly in supplied, verifiable evidence rather than conjecture.
- Preserve vendor neutrality across all logical capability definitions.
- Maintain an explicit boundary between probabilistic agent behaviors and deterministic workflow controls.
- State evidence separately from working group interpretation and record unresolved boundaries as open questions.

# References
Validation outcomes are submitted as pull requests or issue proposals to the [Workflows and Process Integration Working Group](../working-groups/workflows-and-process-integration.md)[^evt-wg-workflows-and-process-integration-pr-35].

[^evt-wg-workflows-and-process-integration-file-cd94574f9d34-a7acfb30]: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/AGENTS.md
[^evt-wg-workflows-and-process-integration-pr-35]: https://github.com/aaif/wg-workflows-and-process-integration/pull/35
