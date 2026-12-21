---
type: resource
title: Goose Reference Architecture
description: Open-source general-purpose AI agent runtime and desktop daemon executing
  multi-turn tool workflows over Model Context Protocol and Agent Client Protocol
  with OpenTelemetry tracing.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/05-ai-agent-observability/AAIF-REF-ARCH-GOOSE.md
tags:
- agent-runtime
- mcp
- acp
- observability
- opentelemetry
- langfuse
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:21:33.183479+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-ebe69a7a8f5d-31c4429c
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/05-ai-agent-observability/AAIF-REF-ARCH-GOOSE.md
  author: Matthew Khouzam
  last_modified: '2026-08-19T20:04:48+01:00'
---

# Overview
Goose is an open-source general-purpose AI agent runtime that executes multi-turn tool workflows, manages session persistence via SQLite, and exposes extensibility interfaces through the Model Context Protocol (MCP) and [Agent Client Protocol](../standards/agent-client-protocol.md)[^evt-wg-observability-and-traceability-file-ebe69a7a8f5d-31c4429c]. Maintained under the AAIF ecosystem, it functions as a local system-layer service connecting CLI, desktop, and IDE clients to heterogeneous language model providers and sandboxed extension processes[^evt-wg-observability-and-traceability-file-ebe69a7a8f5d-31c4429c].

# Architecture / Specification
The Goose architecture decouples client presentation from the agent core via `goosed`, an Axum-based HTTP/SSE and stdio server[^evt-wg-observability-and-traceability-file-ebe69a7a8f5d-31c4429c].

## Core Components
- **User Interfaces**: Includes `goose-cli`, an Electron desktop application, and external editor clients (e.g., JetBrains, Zed) connecting via ACP over standard input/output[^evt-wg-observability-and-traceability-file-ebe69a7a8f5d-31c4429c].
- **Server Subsystem (`goosed`)**: Routes incoming requests across endpoints such as `/reply`, `/session`, `/agent`, `/config`, `/recipe`, and `/session_events` using server-sent events (SSE)[^evt-wg-observability-and-traceability-file-ebe69a7a8f5d-31c4429c].
- **Agent Loop and Core**: Coordinates model inference across over 15 LLM providers, mediates tool calls through a Permission Inspector, and filters prompt operations through a Security Manager employing pattern matching and machine learning scanners[^evt-wg-observability-and-traceability-file-ebe69a7a8f5d-31c4429c].
- **Session Persistence**: Employs embedded SQLite via SQLx for thread and event history retention[^evt-wg-observability-and-traceability-file-ebe69a7a8f5d-31c4429c].

## Observability and Telemetry
Goose integrates dual telemetry export pipelines mapped to [OpenTelemetry](../resources/opentelemetry.md) standards:
- **OTLP Pipeline**: Emits structured execution traces over HTTP/protobuf on port 4318, nesting `provider_chat` and `tool_execution` spans under root `agent_reply` spans[^evt-wg-observability-and-traceability-file-ebe69a7a8f5d-31c4429c].
- **[Langfuse](../resources/langfuse.md) Integration**: Directly exports generation observations, tool inputs, and token usage counts to self-hosted or cloud instances[^evt-wg-observability-and-traceability-file-ebe69a7a8f5d-31c4429c].

# References
- [Tracing Landscape](../resources/tracing-landscape.md)
- [Agent Client Protocol](../standards/agent-client-protocol.md)
- [OpenTelemetry](../resources/opentelemetry.md)
- [Langfuse](../resources/langfuse.md)

[^evt-wg-observability-and-traceability-file-ebe69a7a8f5d-31c4429c]: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/05-ai-agent-observability/AAIF-REF-ARCH-GOOSE.md
