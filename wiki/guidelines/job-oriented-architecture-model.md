---
type: guideline
title: Job-Oriented Architecture Model
description: Architectural guideline organizing AAIF reference architectures around
  recognizable practitioner jobs rather than raw agent counts.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/decisions/job-oriented-architecture-model.md
tags:
- guideline
- workflows
- patterns
- reference-architectures
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T09:45:41.098756+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/decisions/job-oriented-architecture-model.md
  author: Zayne Turner
  last_modified: '2026-08-05T23:05:12-04:00'
---

# Overview
The Job-Oriented Architecture Model is an architectural framework proposed within the Workflows and Process Integration Working Group that structures reference architectures around recognizable practitioner jobs rather than raw agent counts [^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62]. In this framework, reference architectures represent complete compositions of capabilities, operational boundaries, guarantees, and exit states designed to achieve a named practitioner objective, whereas workflow patterns serve as modular, independently adoptable solutions to recurring technical problems [^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62].

# Architecture / Specification
The specification establishes clear architectural relationships across reference artifacts [^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62]:
- **Reference Architectures**: Composed of reusable patterns, explicit boundaries, operational guarantees, and clear terminal states aligned with a recognizable practitioner job (e.g., single-agent human approval) [^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62].
- **Patterns**: Independently adoptable building blocks addressing a single recurring workflow concern (such as approval gates, durable waits, or convergence loops), preserving their own invariants, failure modes, and implementation examples across multiple architectures [^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62].
- **Structural Roles**: Single-agent and multi-agent topologies are treated as structural implementation details within architectures rather than primary top-level taxonomy divisions [^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62].
- **Validation Mechanics**: Operational use cases and deployment scenarios validate architectures; mismatches identify missing patterns, architecture variants, or distinct practitioner jobs [^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62].

# Lifecycle History
Proposed on 2026-07-20 in the Workflows and Process Integration Working Group as a decision record replacing generic single-agent and multi-agent scaffolds with concrete practitioner job architectures [^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62].

[^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62]: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/decisions/job-oriented-architecture-model.md
