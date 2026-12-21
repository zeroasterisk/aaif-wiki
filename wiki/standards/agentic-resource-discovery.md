---
type: standard
title: Agentic Resource Discovery
description: Decentralized discovery and verification specification enabling agents
  to resolve, verify, and bind tools, skills, and data resources across trust boundaries.
resource: https://github.com/aaif/wg-observability-and-traceability/issues/49
tags:
- discovery
- verification
- skills
- telemetry
- gateways
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:26:35.696618+00:00'
sources:
- id: evt-wg-observability-and-traceability-issue-49
  resource: https://github.com/aaif/wg-observability-and-traceability/issues/49
  author: 91pavan
  last_modified: '2026-09-02T05:53:28+00:00'
---

# Overview

Agentic Resource Discovery (ARD) is an open specification defining how autonomous agents locate, evaluate provenance for, and dynamically bind external tools, skills, and data endpoints across distributed boundaries.

# Architecture / Specification

## Five-Stage Lifecycle Telemetry

ARD models resource intake through five sequential evaluation phases, validated via OpenTelemetry (OTLP) pipelines mediated by [Agent Gateway](../resources/agentgateway.md) and agent runtimes such as [Goose](../resources/goose.md):[^evt-wg-observability-and-traceability-issue-49]

1. **Discovery**: Resolution of skill manifests and advertised capabilities from remote registries.
2. **Provenance**: Verification of cryptographic signatures, publisher identity, and artifact supply-chain integrity.
3. **Governance**: Policy validation evaluating resource permissions against declared organizational constraints.
4. **Trust Evaluation**: Runtime appraisal scoring endpoint risk and dynamic reputation metrics.
5. **Admission Decision**: Final gatekeeper verdict determining whether a resource is admitted, quarantined, or rejected.

## Telemetry Correlation and Quarantine Invariants

Telemetry emissions link ARD admission verdicts directly to subsequent [Skill](../taxonomy/skill.md) activation using W3C Trace Context propagation.[^evt-wg-observability-and-traceability-issue-49] Quarantined or rejected capabilities record explicit policy refusal telemetry while strictly preventing the emission of fictional downstream execution spans.

# Lifecycle History

The LLM Primitives and Protocol Observability Focus Group within the [Observability and Traceability Working Group](../working-groups/observability-and-traceability.md) initiated a cross-boundary proof of concept to validate experimental `ard.*` and `gen_ai.skill.*` telemetry namespaces between [Agent Gateway](../resources/agentgateway.md) and [Goose](../resources/goose.md).[^evt-wg-observability-and-traceability-issue-49]

[^evt-wg-observability-and-traceability-issue-49]: https://github.com/aaif/wg-observability-and-traceability/issues/49
