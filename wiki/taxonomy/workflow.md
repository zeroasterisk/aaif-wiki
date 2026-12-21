---
type: taxonomy
title: Workflow
description: The primary unit of structured, multi-activity work with a defined goal,
  outcome, and coordination logic.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/taxonomy/terms.md
tags:
- taxonomy
- workflows
- coordination
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:25:32.397108+00:00'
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
A Workflow is the primary unit of structured, multi-activity work with a defined goal and outcome in agentic systems[^evt-wg-workflows-and-process-integration-file-612fd92abd3a-7d19866f]. It is composed of one or more [../taxonomy/activity.md](../taxonomy/activity.md) primitives, their relationships, and the execution logic required to achieve that outcome[^evt-wg-workflows-and-process-integration-file-612fd92abd3a-7d19866f].

# Architecture / Specification
Within the Workflows and Process Integration Working Group taxonomy, Workflows are characterized across several distinct execution dimensions[^evt-wg-workflows-and-process-integration-file-612fd92abd3a-7d19866f]:
- **Workflow Execution**: A runtime instance of a Workflow definition, with independent state and lifecycle progression[^evt-wg-workflows-and-process-integration-file-612fd92abd3a-7d19866f].
- **Workflow State**: The cumulative data representing the execution condition at a specific time, ensuring progress tracking and resumability[^evt-wg-workflows-and-process-integration-file-612fd92abd3a-7d19866f].
- **Workflow Context**: The shared information, inputs, configuration, and execution history available across Activities and boundaries[^evt-wg-workflows-and-process-integration-file-612fd92abd3a-7d19866f].
- **Control Flow**: The ordering, branching, parallelism, and synchronization logic governing Activity dispatch[^evt-wg-workflows-and-process-integration-file-612fd92abd3a-7d19866f].

[^evt-wg-workflows-and-process-integration-file-612fd92abd3a-7d19866f]: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/workstreams/taxonomy/terms.md
