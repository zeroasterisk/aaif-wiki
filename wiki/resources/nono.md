---
type: resource
title: nono
description: Open-source agent runtime security system providing kernel-enforced sandboxing,
  credential confinement, and instruction provenance verification.
resource: https://github.com/aaif/project-proposals/issues/61
tags:
- security
- sandbox
- runtime
- credentials
- sigstore
- proposal
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:00:29.519906+00:00'
sources:
- id: evt-project-proposals-issue-61
  resource: https://github.com/aaif/project-proposals/issues/61
  author: lukehinds
  last_modified: '2026-10-17T08:06:23+00:00'
---

# Overview
`nono` is an open-source runtime security system and AAIF Sandbox project proposal providing kernel-enforced sandboxing, credential confinement, and instruction verification for autonomous AI agents, coding assistants, and Model Context Protocol (MCP) servers.[^evt-project-proposals-issue-61] Created by Luke Hinds, nono establishes composable, host-level execution boundaries outside the agent's control to prevent privilege escalation and credential leakage.[^evt-project-proposals-issue-61]

# Architecture / Specification
nono isolates agent execution through operating system primitives and cryptographic verification:[^evt-project-proposals-issue-61]
- **Kernel-Enforced Sandboxing:** Confines file system access, network endpoints, and execution capabilities across Linux and macOS environments with low latency and zero configuration.[^evt-project-proposals-issue-61]
- **Per-Command Credential Management:** Enforces least privilege across complex toolchains by locking down credentials and secrets away from the agent's direct access.[^evt-project-proposals-issue-61]
- **Instruction and Skill Provenance:** Leverages Sigstore signatures to verify the origin and cryptographic integrity of instruction files (such as `AGENTS.md`), rejecting unsigned or tampered policy files before execution.[^evt-project-proposals-issue-61]
- **Ecosystem Integration:** Works alongside network proxies such as [`agentgateway`](../resources/agentgateway.md) by governing local process boundaries, while securing runtime execution for harnesses like [`goose`](../resources/goose.md), Claude Code, and custom agent frameworks.[^evt-project-proposals-issue-61]

# Lifecycle History
Initiated in February 2026 under the Apache 2.0 license, nono submitted an application for AAIF Sandbox maturity in Project Proposals Issue #61, sponsored by Technical Committee member Sambhav Kothari (Bloomberg).[^evt-project-proposals-issue-61]

# References
- [`goose`](../resources/goose.md)
- [`agentgateway`](../resources/agentgateway.md)
- [`attested-isolated-runtime`](../patterns/attested-isolated-runtime.md)

[^evt-project-proposals-issue-61]: https://github.com/aaif/project-proposals/issues/61
