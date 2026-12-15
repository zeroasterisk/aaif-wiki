---
type: taxonomy
title: Activity
description: Foundational workflow primitive defined as an atomic, bounded unit of
  execution with specified inputs and outputs independent of workflow compositions.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/reporting/2026-08-report.md
tags:
- taxonomy
- workflows
- primitives
- execution
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:25:07.414114+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/reporting/2026-08-report.md
  author: Yaron Schneider
  last_modified: '2026-09-27T17:45:13-07:00'
---

# Overview

An activity is a foundational execution primitive within the AAIF workflow taxonomy, defined as a single, bounded task with explicit input requirements, bounded operations, and structured outputs[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7]. Formally selected over alternative designations such as "step" or "workflow step," an activity is defined independently without circular references to workflows, enabling workflows to be defined as compositions of activities[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].

# Architecture / Specification

Under the Phase One Core Terms adopted by the Workflows & Process Integration Working Group, activity semantics enforce clear boundary separation[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7]:

- **Atomic Primitive**: Defined solely by operational inputs, execution scope, and resulting outputs, preventing circular dependency on higher-level orchestration abstractions[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].
- **Compositional Ordering**: Workflows are formulated downstream as directed compositions, pipelines, or state graphs of activities[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].
- **Boundary Scoping**: Evaluation gates, runtime security checks, and observational assertions occurring across activities are explicitly governed by security and observability models rather than embedded directly in base activity definitions[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].

# Lifecycle History

Adopted in August 2026 as part of the Phase One Core Terms deliverable voted through at the Workflows & Process Integration Working Group plenary[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7]. Ongoing reconciliation was established with the Critical Use Cases workstream to resolve documentation drift and usage preferences between "activity" and informal "step" terminology[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].

[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7]: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/reporting/2026-08-report.md
