---
type: architecture
title: Bounded Autonomous Remediation
description: Reference architecture executing autonomous remediation in isolated work
  areas with deterministic validation gates and safe escalation on non-convergence.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/reporting/2026-09-report.md
tags:
- architecture
- workflows
- autonomy
- remediation
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:31:04.179876+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/reporting/2026-09-report.md
  author: Yaron Schneider
  last_modified: '2026-11-05T08:38:51-08:00'
- id: evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/architectures/bounded-autonomous-remediation.md
  author: Mario Zagar
  last_modified: '2026-11-05T08:39:35-08:00'
---

# Overview
Bounded Autonomous Remediation is an AAIF reference architecture designed to autonomously resolve small, bounded operational problems without requiring human sign-off for each iteration[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e]. It pairs autonomous agent iteration in an isolated work area with strict boundary controls, deterministic acceptance gates, and non-convergence escalation paths[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e].

The architecture applies to business tasks with predetermined scopes, explicit resource budgets, reversible or low-impact effects, and objective acceptance conditions that can be evaluated programmatically without human discretion[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e].

# Architecture / Specification
The architecture composes three core patterns:
- [Bounded Convergence Loop](../patterns/bounded-convergence-loop.md): Limits agent retry loops within predefined token, time, and tool budgets[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e].
- [Deterministic Acceptance Gate](../patterns/deterministic-acceptance-gate.md): Validates candidate results via programmatic tests, schema checks, and policy rules prior to release[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e].
- [Proposal/Execution Split](../patterns/proposal-execution-split.md): Isolates the candidate result from the external effect executor[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e].

### Operational Invariants
- **Bounded Autonomy**: Agent access is strictly constrained to the tools, data, credentials, and budget declared for the single business task[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e].
- **Independent Acceptance**: A deterministic gate independent of the model verifies whether acceptance criteria have been satisfied[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e].
- **Constrained Effect**: Effects are restricted to predeclared, low-impact, or reversible actions (such as opening draft pull requests or filing reconciled records)[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e].
- **Safe Non-Convergence**: Unresolved failures, exceeded budgets, or ambiguous outcomes cleanly escalate to human operators[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e].

# Lifecycle History
Merged into the AAIF repository on August 29, 2026, the architecture was validated against real-world and synthetic maintenance workloads (PR #37)[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e]. Further refinement around deterministic gate minimum evidence criteria (PR #43) and terminology alignment (PR #49) was undertaken in September 2026[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e].

[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e]: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/architectures/bounded-autonomous-remediation.md
[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e]: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/reporting/2026-09-report.md
