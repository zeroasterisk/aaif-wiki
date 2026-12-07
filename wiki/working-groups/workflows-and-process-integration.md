---
type: working-group
title: Workflows & Process Integration Working Group
description: AAIF technical working group establishing shared workflow models, runtime
  primitives, orchestration patterns, and reference architectures.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b26c3390db49bc14bfb71db79eebf41dc499948/reporting/2026-10-report.md
tags:
- governance
- working-group
- workflows
- orchestration
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:43:42.562082+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-97645e09a3ef-9feaa022
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b26c3390db49bc14bfb71db79eebf41dc499948/reporting/2026-10-report.md
  author: Yaron Schneider
  last_modified: '2026-11-30T20:42:07-08:00'
---

# Overview
The Workflows & Process Integration Working Group (WG Workflows & Process Integration) develops vendor-neutral workflow orchestration models, reusable runtime execution primitives, and standardized reference architectures for production agent deployments within the Agentic AI Foundation (AAIF)[^evt-wg-workflows-and-process-integration-file-97645e09a3ef-9feaa022]. Chaired by Yaron Schneider (Diagrid) and Adam Seligman (Workato), the working group bridges practical enterprise workflow patterns with formal agent governance, lifecycle models, and boundary controls[^evt-wg-workflows-and-process-integration-file-97645e09a3ef-9feaa022].

# Architecture / Specification
The working group organizes its technical program across three primary workstreams:

- **Reference Architectures**: Develops end-to-end architectures and component patterns. Deliverables include the single-agent human approval architecture ([`../architectures/single-agent-human-approval.md`](../architectures/single-agent-human-approval.md)), bounded autonomous remediation ([`../architectures/bounded-autonomous-remediation.md`](../architectures/bounded-autonomous-remediation.md)), and multi-agent architectures such as Parallel Research and Merge ([`../architectures/parallel-research-and-merge.md`](../architectures/parallel-research-and-merge.md))[^evt-wg-workflows-and-process-integration-file-97645e09a3ef-9feaa022]. Architectural composition adheres to a strict hierarchy where workflow primitives form patterns, and patterns compose reference architectures[^evt-wg-workflows-and-process-integration-file-97645e09a3ef-9feaa022].
- **Runtime Primitives**: Formalizes twelve foundational runtime primitives (P01 through P12) captured in architectural decision records, defining explicit boundaries, dispatch mechanisms, and state handoffs without hardcoding runtime implementations[^evt-wg-workflows-and-process-integration-file-97645e09a3ef-9feaa022].
- **Critical Use Cases**: Analyzes real-world production deployment shapes across enterprise domains. The workstream maintains a formal Use Case Inventory spanning 88 use cases across 15 industry sectors and an analytical classification schema, both approved by plenary member vote in October 2026[^evt-wg-workflows-and-process-integration-file-97645e09a3ef-9feaa022].

# Lifecycle History
- **October 2026**: Plenary vote approved the 88-entry Use Case Inventory and Classification Schema as formal WG artifacts[^evt-wg-workflows-and-process-integration-file-97645e09a3ef-9feaa022]. Upstream taxonomy integration merged definitions for Discovery, Handoff, Activity, Agentic workflow, Agentic lifecycle, Determinism, and Orchestration into the cross-WG taxonomy[^evt-wg-workflows-and-process-integration-file-97645e09a3ef-9feaa022]. PR #54 established 12 runtime primitives, and PR #56 introduced the first multi-agent architecture ("Parallel Research and Merge")[^evt-wg-workflows-and-process-integration-file-97645e09a3ef-9feaa022].
- **November 2026**: PR #53 merged clarifying that single-agent approval denotes a single agent requesting human sign-off rather than a whole workflow constrained to a solitary agent[^evt-wg-workflows-and-process-integration-file-97645e09a3ef-9feaa022].

[^evt-wg-workflows-and-process-integration-file-97645e09a3ef-9feaa022]: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b26c3390db49bc14bfb71db79eebf41dc499948/reporting/2026-10-report.md
