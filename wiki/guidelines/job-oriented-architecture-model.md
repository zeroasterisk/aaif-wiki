---
type: guideline
title: Job-Oriented Architecture Model
description: Architectural decision organizing reference architectures around recognizable
  practitioner jobs rather than raw agent count topologies.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/decisions/job-oriented-architecture-model.md
tags:
- workflows
- architecture
- adr
- guidelines
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:19:42.581025+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/reference-architectures/decisions/job-oriented-architecture-model.md
  author: Zayne Turner
  last_modified: '2026-08-05T23:05:12-04:00'
---

# Overview

The Job-Oriented Architecture Model is an architecture decision proposed in the [Workflows & Process Integration Working Group](../working-groups/workflows-and-process-integration.md) to structure reference architectures around recognizable practitioner jobs rather than agent topology or count.[^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62] Prior classification split architectures into generic single-agent and multi-agent categories, which described structural properties but failed to communicate business jobs, operational guarantees, or reusable workflow techniques.

Under this model, agent count is treated as a downstream design outcome rather than a primary taxonomy or top-level categorization mechanism.[^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62]

# Architecture / Specification

## Core Principles

- **Reference Architectures**: A complete composition of reusable patterns, required capabilities, boundaries, guarantees, and exit states for an identifiable practitioner job (e.g., [Single-Agent Process with Human Approval](../architectures/single-agent-human-approval.md)).[^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62]
- **Workflow Patterns**: Independently adoptable solutions to recurring workflow problems (such as [Human Approval Gate](../patterns/human-approval-gate.md) or [Proposal/Execution Split](../patterns/proposal-execution-split.md)) that preserve their own invariants, failure modes, and implementation examples.[^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62]
- **Topology as a Characteristic**: Single-agent and multi-agent designations remain structural attributes used within architectures rather than distinct top-level categories.[^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62]
- **Scenario Validation**: Real-world use cases validate architectures; scenarios that fail to align signal a missing variant, an unmapped pattern, or a distinct operational job.[^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62]

## Architectural Consequences

Adopting this model removes generic, topology-only scaffolds and requires incoming architecture proposals to demonstrate a recognizable job, explicit execution guarantees, and an unambiguous composition of modular patterns.[^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62]

# Lifecycle History

Submitted on 2026-07-20 as an Architecture Decision Record in the Workflows & Process Integration Working Group, marked as proposed for working group review and not yet formally adopted.[^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62]

# References

- [Workflows & Process Integration Working Group](../working-groups/workflows-and-process-integration.md)
- [Single-Agent Process with Human Approval](../architectures/single-agent-human-approval.md)
- [Human Approval Gate](../patterns/human-approval-gate.md)

[^evt-wg-workflows-and-process-integration-file-f035520d0488-6fefbf62]: Workflows & Process Integration WG ADR, `workstreams/reference-architectures/decisions/job-oriented-architecture-model.md`.
