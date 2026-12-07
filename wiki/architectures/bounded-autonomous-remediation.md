---
type: architecture
title: Bounded Autonomous Remediation Reference Architecture
description: Reference architecture executing autonomous remediation in isolated work
  environments governed by deterministic acceptance gates and explicit business task
  boundaries.
resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/49
tags:
- architecture
- workflows
- remediation
- governance
- gate
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:18:00.821456+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-pr-49
  resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/49
  author: mzagar
  last_modified: '2026-10-09T11:27:17+00:00'
---

# Overview

The Bounded Autonomous Remediation reference architecture defines an operational model for autonomous incident remediation and system repair governed by deterministic gates, isolated work environments, and explicit execution limits [^evt-wg-workflows-and-process-integration-pr-49]. Under this architecture, incoming business problems are admitted as bounded tasks and resolved via discrete, verifiable workflow activities to prevent uncontained production changes [^evt-wg-workflows-and-process-integration-pr-49].

# Architecture / Specification

The architecture formalizes a clean boundary between overall business scope and internal execution steps [^evt-wg-workflows-and-process-integration-pr-49]:

- **Business Task**: The bounded business problem, ticket, or operational work item admitted to and handled by a run (for example, resolving a specific alert or fixing a drifted service configuration) [^evt-wg-workflows-and-process-integration-pr-49].
- **Activity**: The bounded execution subunits and discrete workflow steps executed by the agent runtime to fulfill the business task (such as running diagnostics, preparing a patch, or executing local unit tests) [^evt-wg-workflows-and-process-integration-pr-49].

## Governance Controls

1. **Task Admission Boundary**: Enforces intake validation ensuring admitted business tasks adhere to approved operational domains and blast-radius constraints before triggering agent runs [^evt-wg-workflows-and-process-integration-pr-49].
2. **Branch and Environment Isolation**: Confines all remediation activities to throwaway sandboxes using [Branch Isolation](../patterns/branch-isolation.md).
3. **Deterministic Verification**: Evaluates generated patches against policy rules and automated test suites through a [Deterministic Acceptance Gate](../patterns/deterministic-acceptance-gate.md).
4. **Human Review Gates**: Intercepts high-impact actions using an [Approval Checkpoint](../patterns/approval-checkpoint.md) or [Human Approval Gate](../patterns/human-approval-gate.md) whenever an activity exceeds autonomy thresholds.

[^evt-wg-workflows-and-process-integration-pr-49]: https://github.com/aaif/wg-workflows-and-process-integration/pull/49
