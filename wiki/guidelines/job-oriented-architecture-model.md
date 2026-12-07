---
type: guideline
title: Job-Oriented Architecture Model
description: Architectural guideline organizing AAIF reference architectures around
  recognizable practitioner jobs and machine-readable workflow specifications.
resource: https://github.com/aaif/wg-workflows-and-process-integration/issues/28
tags:
- architecture
- workflows
- patterns
- specification
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:04:24.407452+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-issue-28
  resource: https://github.com/aaif/wg-workflows-and-process-integration/issues/28
  author: mzagar
  last_modified: '2026-09-24T00:09:43+00:00'
---

# Overview
The Job-Oriented Architecture Model organizes Agentic AI Foundation (AAIF) reference architectures around recognizable practitioner engineering jobs rather than abstract software patterns.[^evt-wg-workflows-and-process-integration-issue-28]

# Architecture / Specification
The model establishes a three-tier structural foundation linking execution problems to documented solutions:[^evt-wg-workflows-and-process-integration-issue-28]
1. **Reusable Patterns**: Atomic building blocks that resolve recurring workflow challenges (e.g., [../patterns/durable-wait.md](../patterns/durable-wait.md), [../patterns/human-approval-gate.md](../patterns/human-approval-gate.md)).[^evt-wg-workflows-and-process-integration-issue-28]
2. **Job-Oriented Reference Architectures**: Compositions combining patterns, capability roles, boundary controls, guarantees, and exit states into complete designs for specific engineering jobs (e.g., [../architectures/single-agent-human-approval.md](../architectures/single-agent-human-approval.md)).[^evt-wg-workflows-and-process-integration-issue-28]
3. **Real-World Scenarios / Use Cases**: Empirical workflows and validation scenarios (e.g., automated invoice processing) demonstrating that a reference architecture satisfies concrete operational constraints.[^evt-wg-workflows-and-process-integration-issue-28]

## North-Star Evolution: Workflow Design Specification (WDS)
The workstream has introduced two strategic end-state options under review for architectural deliverables:[^evt-wg-workflows-and-process-integration-issue-28]
- **Option A (Reusable Guidance Only)**: The reference architecture concludes as a human-readable knowledgebase of patterns, architectures, and scenarios, leaving workflow documentation formats to adopting organizations.[^evt-wg-workflows-and-process-integration-issue-28]
- **Option B (Machine-Readable Workflow Design Specification)**: The reference architecture guides practitioners to compile concrete workflows into a canonical, versioned, schema-valid machine-readable artifact (e.g., YAML-based WDS). From this single source of truth, diagrams, execution views, review materials, and implementation handoffs are deterministically generated.[^evt-wg-workflows-and-process-integration-issue-28]

# Lifecycle History
- Proposed and adopted within `wg-workflows-and-process-integration` as the baseline structure for AAIF reference architectures.
- Expanded via Issue #28 to evaluate specification-driven evolution into machine-readable WDS artifacts.[^evt-wg-workflows-and-process-integration-issue-28]

[^evt-wg-workflows-and-process-integration-issue-28]: https://github.com/aaif/wg-workflows-and-process-integration/issues/28
