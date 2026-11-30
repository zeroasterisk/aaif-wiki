---
type: resource
title: sources-lib
description: Uniform SourceAdapter protocol and standalone binary bridging heterogeneous
  data sources, MCP servers, and A2A agents across polyglot runtimes.
resource: https://github.com/aaif/project-proposals/issues/74
tags:
- interoperability
- rust
- adapters
- mcp
- a2a
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:40:39.255608+00:00'
sources:
- id: evt-project-proposals-issue-74
  resource: https://github.com/aaif/project-proposals/issues/74
  author: joaoalbertocsjunior
  last_modified: '2026-11-26T04:34:18+00:00'
---

# Overview
`sources-lib` is an open-source Rust library and standalone service designed to provide a uniform `SourceAdapter` abstraction across heterogeneous data sources, including local filesystems, shell execution, HTTP polling, Git repositories, databases, Model Context Protocol (MCP) servers, and Agent-to-Agent (A2A) agents [^evt-project-proposals-issue-74]. Originating as the internal integration layer for the [URACE](./urace.md) autonomous agent runtime, `sources-lib` was extracted and proposed as an Agentic AI Foundation Sandbox project to address language fragmentation in agentic data integration [^evt-project-proposals-issue-74].

# Architecture / Specification
The project provides polyglot interoperability by shipping as a standalone binary with an Axum-based HTTP control plane and a JSON-RPC 2.0 machine-to-machine interface [^evt-project-proposals-issue-74]. By decoupling source adapters into an independent process, client runtimes authored in Go, Rust, C++, Java, or other languages can consume data adapters over network boundaries without maintaining language-specific SDKs or hosting a Python runtime [^evt-project-proposals-issue-74].

Key architectural characteristics include:
- **`SourceAdapter` Protocol**: Uniform interface defining source connectivity, data polling, query execution, and synchronization workflows [^evt-project-proposals-issue-74].
- **Protocol Bridging**: Incorporates first-class support for `a2a` agent interfaces and an `mcp_server` adapter kind, exposing Model Context Protocol servers to non-Python environments [^evt-project-proposals-issue-74].
- **Ecosystem Layer**: Operates directly beneath agent routing proxies like [agentgateway](./agentgateway.md) and above low-level protocol SDKs, serving as a unified data and tool ingestion layer [^evt-project-proposals-issue-74].

# Lifecycle History
In November 2026, `sources-lib` was proposed for onboarding into the AAIF Sandbox stage under an Apache-2.0 license and Linux Foundation Minimum Viable Governance (MVG) [^evt-project-proposals-issue-74].

[^evt-project-proposals-issue-74]: https://github.com/aaif/project-proposals/issues/74
