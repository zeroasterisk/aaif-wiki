---
type: resource
title: Warble Army
description: Kubernetes operations toolset and Model Context Protocol server enforcing
  read-only defaults, dry-run remediation, and gated cluster actions.
resource: https://github.com/aaif/project-proposals/issues/77
tags:
- kubernetes
- mcp
- remediation
- sandbox-proposal
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:47:47.691021+00:00'
sources:
- id: evt-project-proposals-issue-77
  resource: https://github.com/aaif/project-proposals/issues/77
  author: warble-tech
  last_modified: '2026-12-03T18:56:42+00:00'
---

# Overview
Warble Army is an open-source Kubernetes triage and remediation toolset under the Apache-2.0 license that exposes cluster observability, manifest analysis, and dry-run remediation tools to AI agents via the Model Context Protocol (MCP) [^evt-project-proposals-issue-77]. It enforces safety boundaries around agent-driven Kubernetes operations through deterministic constraints and namespace isolation [^evt-project-proposals-issue-77].

# Architecture / Specification
Warble Army provides a suite of 22 MCP tools implementing defensive operational patterns [^evt-project-proposals-issue-77]:
- **Read-Only Defaults**: Enforces read-only cluster observation and manifest inspection by default, restricting mutable actions [^evt-project-proposals-issue-77].
- **Guarded Fallback and Rescanning**: LLM-generated patch proposals are passed through static policy scanners (such as Pluto, Polaris, and kube-score) prior to surfacing or applying changes [^evt-project-proposals-issue-77].
- **Gated Execution**: Write and apply operations require explicit approval gates and execute within isolated per-project namespace sandboxes [^evt-project-proposals-issue-77].
- **Gateway Integration**: Bundles configurations for [agentgateway](../resources/agentgateway.md) to enable authenticated routing, CORS policy enforcement, and client rate limiting [^evt-project-proposals-issue-77].

# Lifecycle History
Warble Army applied for AAIF Sandbox hosting via project-proposals issue #77 [^evt-project-proposals-issue-77].

[^evt-project-proposals-issue-77]: https://github.com/aaif/project-proposals/issues/77
