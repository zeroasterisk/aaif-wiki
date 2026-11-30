---
type: pattern
title: Bounded Convergence Loop
description: Iterative workflow pattern safely executing agent task attempts within
  strict budget, scope, and deterministic acceptance gates.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/patterns/bounded-convergence-loop.md
tags:
- workflows
- convergence
- iteration
- guardrails
- reference-architectures
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:31:43.911070+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/patterns/bounded-convergence-loop.md
  author: Mario Zagar
  last_modified: '2026-11-05T08:39:35-08:00'
---

# Overview
The Bounded Convergence Loop pattern provides a structured execution cycle for agent-assisted business tasks that require iterative diagnosis and refinement, such as lint fixes, dependency updates, or documentation repairs [^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8]. Rather than granting an agent open-ended retries or allowing it to self-certify completion, the pattern restricts iteration through explicit task scoping, hard retry budgets, and external deterministic evaluation [^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8].

The pattern is a foundational component of [Bounded Autonomous Remediation](../architectures/bounded-autonomous-remediation.md) and integrates closely with [Deterministic Acceptance Gate](deterministic-acceptance-gate.md), [Proposal/Execution Split](proposal-execution-split.md), and [Durable Wait](durable-wait.md) [^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8].

# Architecture / Specification
Under this pattern, an enclosing workflow engine admits a bounded task and provides the agent only with permitted capabilities and scope [^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8]. After each attempt, a deterministic gate evaluates the candidate result. If accepted and scope-valid, execution proceeds to controlled effects; if rejected, retries are permitted only if declared retry bounds (iteration counts, time, and financial cost limits) remain unexhausted [^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8]. When criteria are exhausted or violated, the loop halts, abstains, or escalates [^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8].

Core invariants governing the pattern include [^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8]:
- Scope, permissions, and acceptance rules are fixed before loop initiation.
- Convergence cannot be declared by the agent; an independent gate must verify every attempt.
- Each retry consumes an explicit budget comprising iteration limits and time or cost constraints.
- Attempt counts, gate outcomes, and terminal decision reasons are recorded in an audit log.
- Gate failures lead exclusively to bounded retries, escalation, or recorded failures—never unbounded execution loops.
- Workflow restarts must recover persisted state, preventing budget resets or unrecorded replay attempts.

# Lifecycle History
Developed and merged as an authoritative pattern by the Workflows and Process Integration Working Group [^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8].

[^evt-wg-workflows-and-process-integration-file-dc0b08806fbd-14b411d8]: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/workstreams/reference-architectures/patterns/bounded-convergence-loop.md
