---
type: taxonomy
title: Three-State Reconciliation
description: Evaluation model comparing agent self-reported claims against independent
  boundary observations across agreement, contradiction, and no-independent-evidence
  states.
resource: https://github.com/aaif/wg-observability-and-traceability/issues/36
tags:
- taxonomy
- telemetry
- observability
- evidence
- wg-observability-and-traceability
status: deprecated
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:01:37.641549+00:00'
sources:
- id: evt-wg-observability-and-traceability-issue-36
  resource: https://github.com/aaif/wg-observability-and-traceability/issues/36
  author: narko4u
  last_modified: '2026-09-19T04:54:01+00:00'
---

# Overview

Three-state reconciliation is an evaluation and evidence model that assesses an agent's self-reported execution claims against independent boundary observations across three distinct states: agreement, contradiction, and the explicit absence of independent evidence[^evt-wg-observability-and-traceability-issue-36]. Rather than treating unobserved boundary events as silent confirmations or negative defaults, the framework requires independent witness channels to explicitly corroborate or disprove internal agent telemetry[^evt-wg-observability-and-traceability-issue-36].

# Architecture / Specification

The evaluation model separates evidence assessment along two primary dimensions prior to reconciliation[^evt-wg-observability-and-traceability-issue-36]:

1. **Observation Source:** Designates where the evidence originated across the system boundary, distinguishing internal agent/runtime self-reports from independent boundary observers such as tools, API gateways, proxies, or downstream infrastructure[^evt-wg-observability-and-traceability-issue-36].
2. **Observation Relationship:** Categorizes the epistemological claim of the observed signal relative to the action, including direct observation, corroborating evidence, contradictory evidence, or derived telemetry[^evt-wg-observability-and-traceability-issue-36].

Reconciliation evaluates agent claims against boundary signals into three discrete states:
- **Agreement:** Independent control-plane telemetry directly corroborates and validates the claimed action[^evt-wg-observability-and-traceability-issue-36].
- **Contradiction:** Independent control-plane telemetry conflicts with or disproves the agent's reported actions or parameter payloads[^evt-wg-observability-and-traceability-issue-36].
- **No Independent Evidence:** Neither confirming nor disproving telemetry is available from boundary observers, preserving an explicit state of unknown assurance[^evt-wg-observability-and-traceability-issue-36].

# Lifecycle History

Formulated within the [Observability and Traceability Working Group](../working-groups/observability-and-traceability.md) to bridge trust gaps between self-reported agent spans and verifiable control-plane logging across runtime boundaries[^evt-wg-observability-and-traceability-issue-36].

[^evt-wg-observability-and-traceability-issue-36]: https://github.com/aaif/wg-observability-and-traceability/issues/36
