---
type: guideline
title: Reference Architecture Validation Guide
description: Operational criteria and procedures for evaluating reference architecture
  fit against real-world use cases using empirical inventory evidence.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/docs/ra-use-case-validation-guide.md
tags:
- guideline
- reference-architecture
- validation
- use-cases
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T09:56:25.422677+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-c88ec331f2fd-2adc5f64
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/docs/ra-use-case-validation-guide.md
  author: Mario Zagar
  last_modified: '2026-09-15T16:19:55-04:00'
---

# Overview
The Reference Architecture Validation Guide defines the standard procedure for evaluating whether a reference architecture (RA) fits a specific real-world use case documented in the foundation's use case catalog [^evt-wg-workflows-and-process-integration-file-c88ec331f2fd-2adc5f64]. The framework provides criteria for human contributors and automated agents to assess architectural boundaries, job alignment, and control surfaces [^evt-wg-workflows-and-process-integration-file-c88ec331f2fd-2adc5f64].

# Architecture / Specification
## Scope and Purpose of Validation
Validation assesses whether a target use case shares the fundamental job and critical boundaries that an RA was designed to solve [^evt-wg-workflows-and-process-integration-file-c88ec331f2fd-2adc5f64]:
- A **`Validated`** status confirms architectural fit; it does not require an existing implementation to already incorporate every technical control (e.g., specific retry configs, hash verification, or idempotency keys) specified by the RA [^evt-wg-workflows-and-process-integration-file-c88ec331f2fd-2adc5f64].
- RAs define the necessary controls for safe execution; validation must not fail an assessment solely because an implementation currently lacks a control that the RA itself prescribes [^evt-wg-workflows-and-process-integration-file-c88ec331f2fd-2adc5f64].

## Evidentiary Standards
- Evidence must be drawn directly from entries in the Use Case Inventory (`../resources/agentic-use-case-inventory.md`) and their primary sources [^evt-wg-workflows-and-process-integration-file-c88ec331f2fd-2adc5f64].
- Illustrative examples embedded within reference architecture specifications do not constitute independent validation evidence [^evt-wg-workflows-and-process-integration-file-c88ec331f2fd-2adc5f64].
- Existing inventory classifications (such as approval gates, workflow pattern designations, and exception escalation paths) serve as admissible evidence, even if narrative documentation lacks full implementation specifics [^evt-wg-workflows-and-process-integration-file-c88ec331f2fd-2adc5f64].

## Validation Procedure
Evaluations follow a three-step protocol [^evt-wg-workflows-and-process-integration-file-c88ec331f2fd-2adc5f64]:
1. Review the RA's purpose, checklist criteria, architectural boundaries, exit states, and guarantees against the target use case.
2. Formulate two or three concise binary checks testing whether the RA solves the primary job, enforces the necessary boundary, and addresses key failure/escalation paths.
3. Document findings concisely with no more than two bullet points each for matched capabilities and unresolved unknowns, submitting via an Issue or PR.

[^evt-wg-workflows-and-process-integration-file-c88ec331f2fd-2adc5f64]: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/docs/ra-use-case-validation-guide.md
