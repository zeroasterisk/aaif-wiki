---
type: guideline
title: Corrective Action Framework
description: Framework defining structured agent failure response categories, autonomy
  bounds, state-handoff payloads, and conformance scenarios for reliable remediation.
resource: https://github.com/aaif/wg-accuracy-and-reliability/pull/23
tags:
- accuracy-and-reliability
- failure-recovery
- guidelines
- conformance
- resilience
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:19:47.760250+00:00'
sources:
- id: evt-wg-accuracy-and-reliability-pr-23
  resource: https://github.com/aaif/wg-accuracy-and-reliability/pull/23
  author: pramodbn27
  last_modified: '2026-12-09T20:41:42+00:00'
---

# Overview

The Corrective Action Framework (Deliverable D5) defines standard operational strategies and structural boundaries for mitigating, containing, and recovering from agent execution failures [^evt-wg-accuracy-and-reliability-pr-23]. Developed within the [Accuracy and Reliability Working Group](../working-groups/accuracy-and-reliability.md), the framework formalizes response mechanisms that transition agent workflows from unmitigated failure states back into compliant operation.

The framework addresses three tiers of corrective response—autonomous correction, architectural resilience patterns, and human intervention—providing clear decision criteria and autonomy boundaries to determine when an automated workflow must escalate to human oversight [^evt-wg-accuracy-and-reliability-pr-23].

# Architecture / Specification

### Response Categories

The framework organizes corrective actions across three distinct operational layers [^evt-wg-accuracy-and-reliability-pr-23]:

1. **Autonomous Correction**: In-band iterative adjustments performed directly by the agent runtime, such as parameter perturbation, prompt refinement, or alternate tool selection, within strictly defined retry budgets.
2. **Resilience Patterns**: Structural execution controls applied by the orchestration engine, including fallback routes, transaction compensation, and [durable wait states](../patterns/durable-wait.md).
3. **Human Intervention**: Out-of-band handoffs transitioning execution context to human operators when confidence thresholds fail, side-effect risks escalate, or autonomy bounds are exceeded.

### Decision Inputs and Autonomy Bounds

Selecting an appropriate recovery tier depends on standardized decision inputs:

- **Failure Severity and Attribution**: Reusing the failure classification and attribution ordering established in Deliverable D1 [^evt-wg-accuracy-and-reliability-pr-23].
- **Side-Effect Safety**: Cross-referencing operational safety baselines (such as side-effect reversibility guarantees) to prevent repeated non-idempotent tool execution.
- **Autonomy Thresholds**: Hard limits that mandate an immediate handoff, including exhausted retry quotas, policy boundary breaches, and high-impact transaction gates.

### Minimum Signal and Handoff Content

When transitioning across tiers or escalating to human operators, the runtime must emit standard telemetry signals in coordination with the [Observability and Traceability Working Group](../working-groups/observability-and-traceability.md) [^evt-wg-accuracy-and-reliability-pr-23]. Handoff state payloads must contain the root cause attribution, historical trace context, intermediate artifacts produced prior to failure, and pending tool-call states.

### Recovery Conformance Scenarios

The framework specifies vendor-neutral conformance test scenarios to validate recovery implementations. These scenarios simulate real-world failure modes—such as service degradations, tool poisoning, and contextual exhaustion—enabling benchmarking via fault-injection tooling [^evt-wg-accuracy-and-reliability-pr-23].

# Lifecycle History

- **Proposed Outline**: Submitted as a draft outline for Deliverable D5 in PR#23, scheduled as a Phase 3 milestone following the stabilization of initial taxonomy deliverables [^evt-wg-accuracy-and-reliability-pr-23].

[^evt-wg-accuracy-and-reliability-pr-23]: https://github.com/aaif/wg-accuracy-and-reliability/pull/23
