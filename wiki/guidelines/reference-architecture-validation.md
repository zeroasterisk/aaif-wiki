---
type: guideline
title: Reference Architecture Validation Guide
description: Standardized evaluation ratings, criteria, and contribution procedures
  for evaluating AAIF reference architecture fit against real-world use cases.
resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/35
tags:
- guidelines
- validation
- reference-architectures
- workflows
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T09:56:28.484288+00:00'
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

The Reference Architecture Validation Guide defines the standard procedure for evaluating whether an AAIF reference architecture accurately models and solves a real-world enterprise or operational use case [^evt-wg-workflows-and-process-integration-pr-35]. It provides contributors with an objective evaluation rubric and intake format to record architecture fit without introducing unverified assumptions or domain conflation.

# Validation Ratings

Validation assessments map a reference architecture against a concrete scenario using four standardized ratings [^evt-wg-workflows-and-process-integration-pr-35]:

- **Validated:** The use case strictly satisfies all qualification criteria of the reference architecture, matches its required capability boundaries, and implements its pattern composition without architectural modifications.
- **Partial:** The use case overlaps with the core job and pattern structure of the architecture, but requires supplementary patterns, additional boundary controls, or custom variant definitions.
- **No Fit:** The use case fundamentally diverges from the architecture's core invariants, such as lacking deterministic evaluation mechanisms or requiring open-ended execution scopes.
- **Candidate:** A proposed or exploratory use case whose operational evidence is under review and not yet sufficient to render a final fit determination.

# Contributor Instructions

When conducting use-case validations, contributors must observe the following constraints [^evt-wg-workflows-and-process-integration-file-cd94574f9d34-a7acfb30]:
- Base evaluations strictly on supplied, verifiable evidence rather than speculative implementations.
- Distinguish illustrative validation scenarios from the universal reference architecture definition.
- Report results via standard validation record PRs or GitHub issues as specified in the workstream contribution framework.

# References

- `../guidelines/reference-architecture-contribution-guide.md`
- `../guidelines/job-oriented-architecture-model.md`
- `../working-groups/workflows-and-process-integration.md`

[^evt-wg-workflows-and-process-integration-file-cd94574f9d34-a7acfb30]: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/AGENTS.md
[^evt-wg-workflows-and-process-integration-pr-35]: https://github.com/aaif/wg-workflows-and-process-integration/pull/35
