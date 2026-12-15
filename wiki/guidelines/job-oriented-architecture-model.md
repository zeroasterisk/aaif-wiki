---
type: guideline
title: Job-Oriented Architecture Model
description: Architectural guideline organizing AAIF reference architectures around
  recognizable practitioner jobs rather than agent topology or agent counts.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/decisions/job-oriented-architecture-model.md
tags:
- architecture
- decisions
- guidelines
- workflows
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T06:57:35.513187+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/decisions/job-oriented-architecture-model.md
  author: Zayne Turner
  last_modified: '2026-08-05T23:05:12-04:00'
---

# Overview

The Job-Oriented Architecture Model is an architectural decision guideline within the Workflows and Process Integration Working Group that structures reference architectures around recognizable practitioner operational jobs rather than agent topology or agent counts [^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62]. It formalizes reference architectures as complete compositions of reusable patterns, operational boundaries, capability requirements, and exit states tailored to specific user tasks [^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62].

This guideline establishes the core distinction between workflow patterns—such as [Human Approval Gate](../patterns/human-approval-gate.md)—and complete reference architectures like [Single-Agent Human Approval](../architectures/single-agent-human-approval.md) [^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62].

# Architecture / Specification

The guideline addresses structural limitations in traditional taxonomy models that categorize systems solely by single-agent or multi-agent boundaries [^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62].

### Structural Principles

- **Job-First Organization:** Practitioners initiate workflows based on operational jobs (such as proposal authorization or bounded autonomous remediation), not predetermined agent counts [^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62].
- **Separation of Architectures and Patterns:** A reference architecture is an end-to-end composition providing guarantees for a specific job; a pattern is an independently adoptable solution to a recurring subproblem with its own invariants and failure modes [^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62].
- **Topology as a Subordinate Attribute:** Single-agent versus multi-agent configurations represent implementation characteristics within an architecture rather than top-level architectural categories [^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62].
- **Scenario Validation:** External use cases validate architectures; when a scenario fails to conform, it indicates a missing pattern variant or an entirely separate practitioner job rather than an arbitrary taxonomy extension [^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62].

### Consequences and Alternatives

The decision replaces generic structural scaffolds with concrete architectures, requiring future proposals to present clear guarantees, pattern compositions, and operational boundaries [^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62]. Considered alternatives included retaining agent counts as top-level taxonomy or nesting job flows under generic topology parents; both were rejected because they grouped systems with fundamentally distinct guarantees and muddied invariant ownership [^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62].

# Lifecycle History

Proposed on 2026-07-20 within the Workflows and Process Integration Working Group under decision record `job-oriented-architecture-model.md` for working group review prior to formal technical adoption [^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62].

# References

[^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62]: AAIF Workflows & Process Integration WG, `workstreams/reference-architectures/decisions/job-oriented-architecture-model.md`.
