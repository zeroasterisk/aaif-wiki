---
type: architecture
title: Bounded Autonomous Remediation
description: Job-oriented reference architecture executing bounded autonomous remediation
  within isolated environments governed by deterministic acceptance gates and escalation
  paths.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/reporting/2026-09-report.md
tags:
- workflows
- reference-architecture
- remediation
- automation
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:54:28.807039+00:00'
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

Bounded Autonomous Remediation is a job-oriented reference architecture designed to resolve narrowly defined operational problems without requiring human sign-off for each intermediate attempt[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e]. It stands as a companion to [Single-Agent Process with Human Approval](single-agent-human-approval.md), allowing autonomous iteration only where independent, deterministic acceptance evidence exists and the permitted external effect is constrained and reversible[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e].

The incoming work item is treated as a bounded "business task" executed through discrete workflow [activities](../../taxonomy/activity.md)[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e]. Typical use cases include opening automated dependency pull requests, resolving linting and typing errors, generating draft corrections, or running non-authoritative data reconciliation batches[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e].

# Architecture / Specification

The architecture composes three foundational patterns[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e]:
1. [Bounded Convergence Loop](../patterns/bounded-convergence-loop.md): Limits agent retry loops with strict iteration, time, and compute budgets.
2. [Deterministic Acceptance Gate](../patterns/deterministic-acceptance-gate.md): Validates candidate results and scope compliance against independent tests or schema checks rather than model self-assessment.
3. [Proposal/Execution Split](../patterns/proposal-execution-split.md): Ensures that the external execution capability cannot be invoked directly by the agent without passing the gate.

### Core Invariants
- **Pre-Declared Scope:** The agent is provisioned only with tools, credentials, data access, and budgets necessary for the specific business task[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e].
- **Independent Acceptance:** An external deterministic gate—never the model itself—determines convergence[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e].
- **Fenced Execution:** Effects are restricted to pre-authorized scopes; the agent works in an isolated or non-authoritative workspace[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e].
- **Safe Non-Convergence:** Budget exhaustion, persistent validation failures, or ambiguous outputs safely route to an audited halt or human escalation[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e].

# Lifecycle History

The specification was merged into the Working Group repository on August 29, 2026 (PR #26)[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e]. Its accompanying validation record (PR #37) merged on September 15, 2026[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e]. PR #43 remains in progress to formalize minimum evidence requirements based on action reversibility and blast radius[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e].

# References

- [Bounded Convergence Loop](../patterns/bounded-convergence-loop.md)
- [Deterministic Acceptance Gate](../patterns/deterministic-acceptance-gate.md)
- [Proposal/Execution Split](../patterns/proposal-execution-split.md)
- [Single-Agent Process with Human Approval](single-agent-human-approval.md)
- [Activity Taxonomy](../../taxonomy/activity.md)

[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e]: Workflows & Process Integration Working Group Monthly Report (September 2026).
[^evt-wg-workflows-and-process-integration-file-58dfe42e59bd-d009744e]: Reference Architecture: Bounded Autonomous Remediation.
