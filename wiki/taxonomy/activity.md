---
type: taxonomy
title: Activity
description: A single, bounded task with defined inputs and outputs that can be tracked
  to completion within a workflow.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/taxonomy/terms.md
tags:
- taxonomy
- workflows
- execution
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T09:50:59.525848+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-612fd92abd3a-7d19866f
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/taxonomy/terms.md
  author: Mario Zagar
  last_modified: '2026-08-28T22:43:08-04:00'
- id: evt-wg-workflows-and-process-integration-pr-31
  resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/31
  author: mzagar
  last_modified: '2026-08-29T02:43:08+00:00'
---

# Overview
An Activity is a single, bounded task with defined inputs and outputs that can be tracked to completion within an agentic workflow.[^evt-wg-workflows-and-process-integration-file-612fd92abd3a-7d19866f] Standardized by the [Workflows and Process Integration Working Group](../working-groups/workflows-and-process-integration.md), Activity serves as an autonomous primitive replacing previously fragmented terms such as 'Workflow Step' or 'Workflow Task'.[^evt-wg-workflows-and-process-integration-pr-31]

# Architecture / Specification
Activities provide foundational modularity across workflow systems:[^evt-wg-workflows-and-process-integration-file-612fd92abd3a-7d19866f]

- **Bounded Scope**: Each activity enforces clear input contracts, bounded execution semantics, and observable outputs, ensuring its lifecycle and telemetry can be traced independently.[^evt-wg-workflows-and-process-integration-file-612fd92abd3a-7d19866f]
- **Workflow Relationship**: A workflow is composed of one or more activities, their control flow dependencies, and runtime data exchanges to achieve a broader objective.[^evt-wg-workflows-and-process-integration-file-612fd92abd3a-7d19866f]
- **Non-Circular Primitives**: Defining Activity independently of Workflow avoids circular dependency definitions between the unit of work and the orchestration mechanism.[^evt-wg-workflows-and-process-integration-pr-31]

[^evt-wg-workflows-and-process-integration-file-612fd92abd3a-7d19866f]: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/taxonomy/terms.md
[^evt-wg-workflows-and-process-integration-pr-31]: https://github.com/aaif/wg-workflows-and-process-integration/pull/31
