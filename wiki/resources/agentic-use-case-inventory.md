---
type: resource
title: Agentic Use Case Inventory
description: Curated empirical catalog of production agentic workflows classified
  across structural dimensions, evidentiary standards, and failure modes.
resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/41
tags:
- workflows
- use-cases
- inventory
- evaluation
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:11:15.154541+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-pr-41
  resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/41
  author: jodeev
  last_modified: '2026-10-01T14:35:56+00:00'
- id: evt-wg-workflows-and-process-integration-file-c10bbaa87c3e-880211ae
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/critical-use-cases/use-case-inventory.md
  author: Jodee Varney
  last_modified: '2026-10-01T07:35:55-07:00'
- id: evt-wg-workflows-and-process-integration-file-5028db4c24a1-b054a303
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/critical-use-cases/README.md
  author: Jodee Varney
  last_modified: '2026-10-01T07:36:14-07:00'
---

# Overview

The Agentic Use Case Inventory is an empirical catalog maintained by the Workflows & Process Integration Working Group's Critical Use Cases workstream, capturing real-world, deployed agentic workflows mapped against standardized classification dimensions[^evt-wg-workflows-and-process-integration-file-c10bbaa87c3e-880211ae][^evt-wg-workflows-and-process-integration-file-5028db4c24a1-b054a303]. The inventory is structured to discover recurring workflow shapes—such as bounded loops or human-in-the-loop checkpoints—across horizontal business functions and industry-specific domains[^evt-wg-workflows-and-process-integration-file-5028db4c24a1-b054a303].

# Architecture / Specification

Each row in the inventory is evaluated against its specific cited implementation rather than its generic use case name[^evt-wg-workflows-and-process-integration-file-6cdd0fb97084-5ba45ebc]. Workflows are classified across five structural design dimensions and seven descriptive fields:

- **Classification Dimensions**: Trigger (external event, schedule, human prompt), HITL Pattern, Agent Count, Coordination Mechanism (deterministic code versus runtime LLM reasoning), and Workflow Pattern (pipeline, fan-out/join, or iterative loop)[^evt-wg-workflows-and-process-integration-file-6cdd0fb97084-5ba45ebc].
- **Supporting Fields**: Observed agent execution duration, tools and systems, key failure modes, preconditions, and source notes[^evt-wg-workflows-and-process-integration-file-6cdd0fb97084-5ba45ebc].

### Evidentiary Standard

Entries in the inventory must meet rigorous public verifiability standards[^evt-wg-workflows-and-process-integration-pr-41][^evt-wg-workflows-and-process-integration-file-5028db4c24a1-b054a303]:
- **Preferred**: Vendor product documentation or official announcements with named customer production deployments (target: three independent citations per row)[^evt-wg-workflows-and-process-integration-pr-41][^evt-wg-workflows-and-process-integration-file-5028db4c24a1-b054a303].
- **Acceptable**: Official vendor documentation evidencing production capability at scale without a named customer disclosure[^evt-wg-workflows-and-process-integration-pr-41][^evt-wg-workflows-and-process-integration-file-5028db4c24a1-b054a303].
- **Excluded**: Secondary blogs, analyst market sizing, academic preprints, individual personal write-ups, or unverified claims[^evt-wg-workflows-and-process-integration-pr-41][^evt-wg-workflows-and-process-integration-file-5028db4c24a1-b054a303].

# Lifecycle History

In PR #41, the Critical Use Cases workstream initiated a major source verification pass across all categories, purging stale secondary citations, standardizing HITL gate values, providing explicit rationales for multi-agent classifications, and codifying the production deployment evidentiary standard[^evt-wg-workflows-and-process-integration-pr-41].

# References

- [Classification Schema](../resources/agentic-use-case-classification.md)
- [Workflows & Process Integration Working Group](../working-groups/workflows-and-process-integration.md)
- [Workflow Pattern Template](../guidelines/workflow-pattern-template.md)

[^evt-wg-workflows-and-process-integration-file-5028db4c24a1-b054a303]: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/critical-use-cases/README.md
[^evt-wg-workflows-and-process-integration-file-c10bbaa87c3e-880211ae]: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/critical-use-cases/use-case-inventory.md
[^evt-wg-workflows-and-process-integration-pr-41]: https://github.com/aaif/wg-workflows-and-process-integration/pull/41
