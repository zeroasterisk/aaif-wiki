---
type: guideline
title: Job-Oriented Architecture Model
description: Architectural guideline organizing AAIF reference architectures into
  a three-tier hierarchy of reusable patterns, job-oriented architectures, and scenario
  evaluations.
resource: https://github.com/aaif/wg-workflows-and-process-integration/issues/28
tags:
- workflows
- reference-architectures
- patterns
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:38:01.110055+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-issue-28
  resource: https://github.com/aaif/wg-workflows-and-process-integration/issues/28
  author: mzagar
  last_modified: '2026-09-24T00:09:43+00:00'
---

# Overview

The Job-Oriented Architecture Model organizes Agentic AI Foundation reference architectures around identifiable practitioner jobs, establishing a structured composition hierarchy from atomic workflow patterns up to operational architectures validated by real-world scenarios. It provides a shared framework for evaluating agentic systems across capability roles, system boundaries, operational guarantees, and exit states.

# Architecture / Specification

Under this model, reference architecture artifacts are structured across three compositional tiers[^evt-wg-workflows-and-process-integration-issue-28]:

1. **Reusable Patterns**: Modular, focused primitives that resolve a single recurring workflow challenge, such as [durable wait](../patterns/durable-wait.md) or [human approval gate](../patterns/human-approval-gate.md).
2. **Job-Oriented Reference Architectures**: Compositions combining capability roles, boundary controls, behavioral guarantees, exit conditions, and underlying patterns to satisfy a recognizable practitioner job.
3. **Real-World Scenarios**: Concrete operational use cases (such as invoice processing) used to test and verify whether a reference architecture adequately addresses practitioner requirements.

## Prospective End-State Models

The [Workflows and Process Integration Working Group](../working-groups/workflows-and-process-integration.md) is evaluating two prospective end states for the reference architecture knowledge base[^evt-wg-workflows-and-process-integration-issue-28]:

- **Option A (Reusable Guidance Only)**: The reference architecture remains an explanatory, human-readable catalog of patterns, reference architectures, and scenario validations, leaving internal workflow documentation formats to individual adopting organizations.
- **Option B (Workflow Design Specification)**: The reference architecture guides users to produce a versioned, schema-valid, machine-readable Workflow Design Specification (WDS) in formats such as YAML, treating diagrams, architecture reviews, and engineering handoffs as generated downstream views of the canonical specification.

# Lifecycle History

The Reference Architectures Workstream established the job-oriented foundation to structure workflow pattern contributions, with subsequent discussions initiated to assess machine-readable specification formats alongside standard guidance documentation[^evt-wg-workflows-and-process-integration-issue-28].

[^evt-wg-workflows-and-process-integration-issue-28]: https://github.com/aaif/wg-workflows-and-process-integration/issues/28
