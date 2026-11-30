---
type: resource
title: OpenTelemetry Reference Architecture
description: Vendor-neutral telemetry substrate standardizing agent traces, metrics,
  logs, OTLP pipelines, and gen_ai semantic conventions.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/05-ai-agent-observability/AAIF-REF-ARCH-OTEL.md
tags:
- observability
- opentelemetry
- otlp
- semantic-conventions
- spans
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T09:48:37.455445+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/05-ai-agent-observability/AAIF-REF-ARCH-OTEL.md
  author: Matthew Khouzam
  last_modified: '2026-08-19T20:04:48+01:00'
---

# Overview

OpenTelemetry (OTel) is a vendor-neutral observability framework defining how traces, metrics, and logs are instrumented, collected, processed, and exported across distributed software, serving as a core telemetry substrate for AI agent infrastructure [^evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a]. It defines application instrumentation SDKs, the OpenTelemetry Protocol (OTLP) wire protocol, the OpenTelemetry Collector processing pipeline, and standardized `gen_ai.*` semantic conventions [^evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a].

# Architecture / Specification

### Pipeline Architecture
The OpenTelemetry reference architecture spans from code-level instrumentation to external ingestion platforms [^evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a]:
- **Instrumentation Layer**: Agent code, LLM gateways, and MCP servers instrument operations using language SDKs (Python, Java, Go) generating standard spans, metrics, and log events [^evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a].
- **Transport**: Telemetry streams over OTLP using gRPC (port 4317) or HTTP/Protobuf/JSON (port 4318) [^evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a].
- **OTel Collector Pipeline**: Composed of Receivers (OTLP, Prometheus, Hostmetrics), Processors (batching, memory limiter, PII scrubbing), and Exporters routing to backends [^evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a].
- **Semantic Conventions**: Maps agent reasoning steps, model invocations, prompt token counts, and tool invocations via standardized attributes such as `gen_ai.*` [^evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a].

### Assessment for Agent Workloads
- **Observability**: High coverage across distributed system boundaries; bridges AI harness operations with infrastructure and network telemetry [^evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a].
- **Security & PII**: Collector processors can scrub API keys and sensitive prompt contexts prior to egress [^evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a].
- **Storage & Compute Overhead**: Batching and buffering reduce IO latency, though high-frequency agent tool execution can generate significant span volume requiring selective sampling [^evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a].

# Lifecycle History

- Documented by the Observability and Traceability Working Group in reference architecture `AAIF-REF-ARCH-OTEL.md` [^evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a].

[^evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a]: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/05-ai-agent-observability/AAIF-REF-ARCH-OTEL.md
