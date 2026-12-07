---
type: resource
title: OpenTelemetry for Agentic AI
description: Vendor-neutral telemetry substrate standardizing agent traces, metrics,
  logs, OTLP pipelines, and GenAI semantic conventions.
resource: https://github.com/aaif/wg-observability-and-traceability/pull/67
tags:
- observability
- telemetry
- opentelemetry
- tracing
- standards
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:28:20.490135+00:00'
sources:
- id: evt-wg-observability-and-traceability-pr-67
  resource: https://github.com/aaif/wg-observability-and-traceability/pull/67
  author: StevenMih
  last_modified: '2026-10-28T17:14:13+00:00'
---

# Overview

OpenTelemetry is an open-source, vendor-neutral observability framework providing standardized distributed tracing, metrics, and logging pipelines across distributed systems [^evt-wg-observability-and-traceability-pr-67]. Within agentic AI architectures, OpenTelemetry's GenAI semantic conventions standardize LLM interactions, prompts, completions, and tool executions, though specialized architectural seams are required to bridge streaming operational telemetry with signed, tamper-evident execution records [^evt-wg-observability-and-traceability-pr-67].

# Architecture / Specification

## GenAI Semantic Conventions and Execution Telemetry

OpenTelemetry instruments agentic systems by defining standardized attribute naming, event models, and span hierarchies for foundation model queries and tool invocations [^evt-wg-observability-and-traceability-pr-67]. Within the [../working-groups/observability-and-traceability.md](../working-groups/observability-and-traceability.md) working group, these conventions serve as the primary operational telemetry substrate for capturing multi-step agent decision trees and environmental interactions [^evt-wg-observability-and-traceability-pr-67].

## Seams Between Telemetry and Signed Evidence Records

Standard OpenTelemetry GenAI conventions focus on performance and diagnostic telemetry rather than non-repudiation or tamper-evident attestation [^evt-wg-observability-and-traceability-pr-67]. A working proposal identifies five critical architectural seams where OpenTelemetry GenAI telemetry interfaces with signed [../taxonomy/action-record.md](../taxonomy/action-record.md) structures and [../standards/evidence-record-spec.md](../standards/evidence-record-spec.md) artifacts [^evt-wg-observability-and-traceability-pr-67]:

1. **Span to Record Join**: Establishing unambiguous, cryptographically verifiable correlation between transient distributed tracing span identifiers and immutable signed action capsules [^evt-wg-observability-and-traceability-pr-67].
2. **Decision and Approval**: Linking explicit authorization receipts, policy approvals, and human-in-the-loop sign-offs directly to decision spans [^evt-wg-observability-and-traceability-pr-67] (see [../patterns/approval-checkpoint.md](../patterns/approval-checkpoint.md)).
3. **Effect Target and Status**: Propagating external side-effect targets, resource modification states, and system mutation outcomes into trace context [^evt-wg-observability-and-traceability-pr-67].
4. **Evidence Origin**: Binding observation vantage points, context retrieval sources, and witness records to telemetry events [^evt-wg-observability-and-traceability-pr-67].
5. **Integrity Without Disclosure**: Preserving cryptographic integrity and post-execution verifiability without exposing confidential prompt contents or sensitive payload data [^evt-wg-observability-and-traceability-pr-67].

[^evt-wg-observability-and-traceability-pr-67]: https://github.com/aaif/wg-observability-and-traceability/pull/67
