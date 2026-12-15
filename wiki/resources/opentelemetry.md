---
type: resource
title: OpenTelemetry Reference Architecture
description: Vendor-neutral telemetry substrate standardizing agent traces, metrics,
  logs, OTLP pipelines, and GenAI semantic conventions across AI infrastructure.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/05-ai-agent-observability/AAIF-REF-ARCH-OTEL.md
tags:
- observability
- tracing
- opentelemetry
- reference-architecture
- telemetry
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:01:56.682797+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/05-ai-agent-observability/AAIF-REF-ARCH-OTEL.md
  author: Matthew Khouzam
  last_modified: '2026-08-19T20:04:48+01:00'
---

# Overview
OpenTelemetry (OTel) serves as the vendor-neutral observability substrate within the Agentic AI Foundation ecosystem, defining standardized mechanisms for instrumenting, collecting, processing, and exporting traces, metrics, and logs across AI agent infrastructure [^evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a]. Rather than functioning as an analysis UI or storage backend, OTel operates as the core telemetry plumbing connecting agent runtimes, LLM gateways, and Model Context Protocol (MCP) servers to diverse downstream observability backends [^evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a].

# Architecture / Specification
The reference architecture spans the complete telemetry pipeline from SDK instrumentation to backend ingestion [^evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a]:

- **Instrumentation Layer**: AI agent applications, LLM gateways, and MCP tool servers integrate language-specific SDKs (such as Python 1.25.0, Java 1.40.0, and Go 1.28.0) using standardized GenAI semantic conventions (`gen_ai.*`) [^evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a].
- **Transport Protocol (OTLP)**: Telemetry is serialized using OpenTelemetry Protocol (OTLP 1.3.0) and transmitted via gRPC (port 4317) or HTTP/protobuf and HTTP/JSON (port 4318) [^evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a].
- **OTel Collector Pipeline**: A decoupled OTel Collector daemon (version 0.104.0) coordinates ingestion through configurable receiver plugins (OTLP, Prometheus, Jaeger), processing stages (batching, attribute filtering, PII redaction), and exporter targets [^evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a].
- **Semantic Conventions**: Governed by Semantic Conventions version 1.27.0, spans define standardized attributes for model invocations, prompt and completion tokens, tool call executions, and inference latency [^evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a].

OTel integrates with foundational telemetry standards including the [Agent Behavior Trace Model](../standards/agent-behavior-trace-model.md) and cross-boundary correlation mechanisms detailed in the [Cross-Boundary Observability Model](cross-boundary-observability-model.md) [^evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a].

# Lifecycle History
The reference architecture document was curated and merged under `tracing_landscape/05-ai-agent-observability/` by the [Observability and Traceability Working Group](../working-groups/observability-and-traceability.md) [^evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a].

# References
- Observability and Traceability Repository: https://github.com/aaif/wg-observability-and-traceability [^evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a]
- OpenTelemetry Specification Repository: https://github.com/open-telemetry/opentelemetry-specification [^evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a]

[^evt-wg-observability-and-traceability-file-1d5077c7f2d1-16c36d9a]: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/05-ai-agent-observability/AAIF-REF-ARCH-OTEL.md
