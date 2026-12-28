---
type: pattern
title: Scoped Agent Review
description: Workflow governance pattern separating artifact generation from specialized
  reviewer agents through bounded briefs, explicit verification scopes, and mandatory
  human confirmation for persistent rules.
resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/73
tags:
- workflow
- pattern
- producer-reviewer
- governance
- review
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:28:30.088035+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-pr-73
  resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/73
  author: Zaious
  last_modified: '2026-12-27T13:03:22+00:00'
---

# Overview

The Scoped Agent Review pattern separates artifact generation from critical evaluation by assigning independent reviewer agents to inspect explicit, bounded dimensions of an artifact.[^evt-wg-workflows-and-process-integration-pr-73] Rather than delegating review authority to a monolithic critic or embedding critique within the generating agent's internal loop, this pattern establishes external review briefs, records explicit tri-state coverage outcomes, and mandates human arbitration before reviewer-discovered constraints are promoted to system policy.[^evt-wg-workflows-and-process-integration-pr-73]

This pattern complements structural governance mechanisms such as the [Proposal-Execution Split](../patterns/proposal-execution-split.md), [Deterministic Acceptance Gate](../patterns/deterministic-acceptance-gate.md), and [Human Approval Gate](../patterns/human-approval-gate.md) by mitigating review confirmation bias, detecting regressions across iterative revisions, and keeping review briefs outside the model's self-contained context.[^evt-wg-workflows-and-process-integration-pr-73]

# Architecture / Specification

Scoped Agent Review operates on the assumption that producer and reviewer agents share a common trust boundary, while workflow briefs, artifact versions, and review findings are stored in an external orchestration layer.[^evt-wg-workflows-and-process-integration-pr-73]

```
+------------------+        Artifact Revision
| Producer Agent   | ----------------------------------+
+------------------+                                   |
         ^                                             v
         | Remediation Loops                  +------------------+
         +----------------------------------- | Workflow Engine  | <--- External Briefs
                                              +------------------+
                                                       |
                                    Scoped Task Brief  |
                                                       v
                                              +------------------+
                                              | Reviewer Agent   |
                                              +------------------+
                                                       |
                                       Scoped Findings |
                                                       v
                                              +------------------+
                                              | Human Principal  | ---> Promoted Rules for
                                              | (Arbitration)    |      Future Briefs
                                              +------------------+
```

The pattern establishes four operational invariants:

1. **Independent Scope and Regression Re-checking**: Modifications applied to satisfy one reviewer's feedback cannot be assumed safe for previously passed scopes. Changes trigger targeted re-evaluation by impacted review roles.[^evt-wg-workflows-and-process-integration-pr-73]
2. **Unbiased Review Briefs**: Review dispatch prompts and briefs must remain strictly descriptive and must not supply expected outcomes or presuppose clean state, which otherwise induces confirmation bias.[^evt-wg-workflows-and-process-integration-pr-73]
3. **Tri-State Finding Logging**: Review telemetry and records must explicitly differentiate unexamined criteria (`not_checked`) from verified clean criteria (`no_findings`), preventing partial audits from being treated as full passes.[^evt-wg-workflows-and-process-integration-pr-73]
4. **Human Rule Ratification**: If a reviewer agent identifies an undocumented rule or standard during critique, the proposed constraint cannot automatically bind future production cycles until an authorized human principal ratifies it into the formal review brief.[^evt-wg-workflows-and-process-integration-pr-73]

# Lifecycle History

- **2026-12**: Proposed as `patterns/scoped-agent-review.md` in PR #73 within the Workflows and Process Integration Working Group, drawing on practitioner experiences with producer–reviewer architectures and review isolation.[^evt-wg-workflows-and-process-integration-pr-73]

# References

- Workflows and Process Integration Working Group PR #73: "Patterns: add scoped agent review for producer–reviewer workflows".[^evt-wg-workflows-and-process-integration-pr-73]
- AAIF Workflows and Process Integration Discussion #61: Multi-Agent Producer–Reviewer Architecture.[^evt-wg-workflows-and-process-integration-pr-73]

[^evt-wg-workflows-and-process-integration-pr-73]: https://github.com/aaif/wg-workflows-and-process-integration/pull/73
