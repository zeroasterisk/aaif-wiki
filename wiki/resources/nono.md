---
type: resource
title: nono Agent Runtime Security
description: Host-level runtime security system providing kernel-enforced sandboxing,
  credential confinement, and Sigstore-based instruction verification for AI agents.
resource: https://github.com/aaif/project-proposals/issues/61
tags:
- security
- sandbox
- kernel-isolation
- sigstore
- credentials
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:46:04.287667+00:00'
sources:
- id: evt-project-proposals-issue-61
  resource: https://github.com/aaif/project-proposals/issues/61
  author: lukehinds
  last_modified: '2026-10-17T08:06:23+00:00'
---

# Overview

nono is an open-source agent runtime security platform providing kernel-enforced sandboxing, fine-grained credential confinement, and instruction verification across local host environments [^evt-project-proposals-issue-61]. Originating in February 2026 by Sigstore creator Luke Hinds, nono applies composable security policies that remain strictly outside an agent's operational control, ensuring least-privilege tool execution across development workstations, CI pipelines, and production deployments [^evt-project-proposals-issue-61].

Architecturally, nono governs local host execution boundaries, complementing network-level mediation frameworks like [AgentGateway](agentgateway.md) while securing runtimes such as [Goose](goose.md) and Model Context Protocol servers [^evt-project-proposals-issue-61].

# Architecture / Specification

nono implements defense-in-depth across the agent-system boundary [^evt-project-proposals-issue-61]:
- **Kernel Sandboxing**: Applies OS-level isolation on Linux and macOS to restrict filesystem mutations, binary execution, and network interfaces on a per-command basis [^evt-project-proposals-issue-61].
- **Credential Protection**: Enforces policy-defined isolation around API keys, secrets, and environment variables, shielding sensitive authentication tokens from prompt leakage or rogue tool consumption [^evt-project-proposals-issue-61].
- **Instruction Verification**: Utilizes Sigstore digital signatures to verify the authenticity and source-code origin of instruction files (such as `AGENTS.md`), blocking execution if instructions have been tampered with or lack valid provenance [^evt-project-proposals-issue-61].
- **Interoperability**: Secures standalone agent runtimes (Claude Code, Goose, OpenCode) as well as frameworks such as ADK, Pydantic AI, and LangChain [^evt-project-proposals-issue-61].

# Lifecycle History

Created in February 2026, nono developed an open governance model with design proposals governed through NEPs [^evt-project-proposals-issue-61]. In Issue #61, nono was formally submitted for AAIF Sandbox incubation under Apache 2.0 with sponsorship from Technical Committee member Sambhav Kothari of Bloomberg [^evt-project-proposals-issue-61].

[^evt-project-proposals-issue-61]: https://github.com/aaif/project-proposals/issues/61
