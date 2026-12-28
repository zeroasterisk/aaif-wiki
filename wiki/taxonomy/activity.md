---
type: taxonomy
title: Activity
description: A single bounded unit of execution with defined inputs and outputs, serving
  as the foundational building block composed into agent workflows.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/reporting/2026-08-report.md
tags:
- taxonomy
- activity
- primitives
- workflows
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:39:24.245486+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/reporting/2026-08-report.md
  author: Yaron Schneider
  last_modified: '2026-09-27T17:45:13-07:00'
---

# Overview

An activity is a single bounded unit of execution possessing defined inputs and outputs within an agentic system[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7]. Adopted by the [Workflows and Process Integration Working Group](../working-groups/workflows-and-process-integration.md) in August 2026 as part of its Phase One Core Terms, the definition of activity deliberately omits references to workflows, establishing a standalone execution primitive and eliminating circular definition dependencies[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].

# Architecture / Specification

Key definitional characteristics of an activity include:

- **Autonomy Boundary**: Encompasses a discrete task executed by an agent, tool, or human participant without requiring persistent coordination logic[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].
- **Compositional Base**: Forms the atomic building block for composite [workflow](../taxonomy/workflow.md) structures[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].
- **Naming Resolution**: Formally chosen over synonyms such as 'step' or 'workflow step' to avoid presupposing workflow context, though practitioner use case documentation continues to navigate natural phrasing differences[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].
- **Scope Isolation**: Excludes gate, check, and evaluation semantics, which are maintained by security and reliability working groups[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].

# Lifecycle History

Ratified at the August 2026 plenary as part of the first deliverable shipped by the Workflows & Process Integration WG, with ongoing harmonization across upstream cross-WG taxonomy bodies[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].

[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7]: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/reporting/2026-08-report.md
