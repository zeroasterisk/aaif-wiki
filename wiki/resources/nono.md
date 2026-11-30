---
type: resource
title: nono
description: Open-source agent runtime security tool providing kernel-enforced sandboxing,
  credential isolation, and instruction verification.
resource: https://github.com/aaif/project-proposals/issues/61
tags:
- security
- sandbox
- runtime
- credentials
- mcp
- tooling
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:23:15.551921+00:00'
sources:
- id: evt-project-proposals-issue-61
  resource: https://github.com/aaif/project-proposals/issues/61
  author: lukehinds
  last_modified: '2026-10-17T08:06:23+00:00'
---

# Overview
`nono` is an open-source agent runtime security tool providing kernel-enforced sandboxing, credential isolation, and instruction verification with minimal overhead and zero mandatory setup [^evt-project-proposals-issue-61]. Created in February 2026 by Luke Hinds, nono secures coding and general-purpose agents, custom frameworks, and [Model Context Protocol](../standards/agent-plugins.md) (MCP) servers through composable policies that remain strictly outside the agent's control [^evt-project-proposals-issue-61].

In October 2026, nono was submitted as an incubation proposal to join the AAIF under the [Sandbox lifecycle stage](../policies/project-lifecycle-policy.md), sponsored by Technical Committee member Sambhav Kothari of Bloomberg [^evt-project-proposals-issue-61].

# Architecture / Specification
Nono governs host-level process execution, complementing network-level proxies in the agent boundary [^evt-project-proposals-issue-61]:
- **Kernel-Enforced Sandboxing**: Implements fine-grained per-command isolation across Linux and macOS host runtimes to restrict subtool invocation [^evt-project-proposals-issue-61].
- **Credential Management**: Locks down API keys, enterprise secrets, and environment tokens against exfiltration or unauthorized access by untrusted subagents [^evt-project-proposals-issue-61].
- **Instruction and Skill Provenance**: Verifies the origin and cryptographic integrity of policy-covered instruction files (such as `AGENTS.md` and [Agent Skills](../standards/agent-skills.md)) via Sigstore signatures, rejecting unauthenticated or tampered content before access [^evt-project-proposals-issue-61].
- **MCP Server Confinement**: Confines MCP servers to the exact files, network endpoints, and credentials declared in policy, providing OS-layer enforcement under the MCP authorization model [^evt-project-proposals-issue-61].
- **Upstream Gateway Integration**: Relays external network traffic upstream to mediation intermediaries such as [AgentGateway](../resources/agentgateway.md) or agent routers while restricting host actions [^evt-project-proposals-issue-61].
- **Integration with Goose**: Delivers native runtime security and Linux sandboxing for [Goose](../resources/goose.md) agent sessions [^evt-project-proposals-issue-61].

# Lifecycle History
- **February 2026**: Initial project creation by Luke Hinds [^evt-project-proposals-issue-61].
- **October 2026**: Proposed to the Agentic AI Foundation for Sandbox onboarding in Issue #61 of `aaif/project-proposals`, sponsored by Sambhav Kothari [^evt-project-proposals-issue-61].

# References
- [nono GitHub Repository](https://github.com/nolabs-ai/nono)
- [AAIF Project Proposal #61](https://github.com/aaif/project-proposals/issues/61)

[^evt-project-proposals-issue-61]: https://github.com/aaif/project-proposals/issues/61
