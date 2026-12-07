---
type: resource
title: Quilzo
description: Self-hosted agent governance platform enforcing declarative capabilities,
  passkey-bound human approvals, and signed append-only action logs.
resource: https://github.com/aaif/project-proposals/issues/79
tags:
- governance
- control-plane
- mcp
- sandbox-proposal
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:47:47.691021+00:00'
sources:
- id: evt-project-proposals-issue-79
  resource: https://github.com/aaif/project-proposals/issues/79
  author: rsh1k
  last_modified: '2026-12-03T18:56:51+00:00'
---

# Overview
Quilzo is an open-source, self-hosted agent governance platform designed to enforce operational boundaries, human sign-offs, and verifiable audit trails over AI agent actions [^evt-project-proposals-issue-79]. Built as a single dependency-free Go binary under the Apache-2.0 license, Quilzo mediates agent actions via Model Context Protocol (MCP) and Agent-to-Agent (A2A) interfaces [^evt-project-proposals-issue-79].

# Architecture / Specification
Quilzo implements several architectural guardrails outside the model context [^evt-project-proposals-issue-79]:
- **Declarative Agent Manifests**: Capabilities, tools, autonomy budgets, and mandatory approval triggers (`ask_first`) are specified in declarative configuration documents enforced by the runtime rather than LLM prompts [^evt-project-proposals-issue-79].
- **Hardware-Bound Approvals**: Human approval decisions are bound via WebAuthn/passkey assertions over SHA-256 action hashes and associated cited evidence, preventing agents from self-approving actions [^evt-project-proposals-issue-79].
- **Cryptographic Action Ledger**: Execution runs, approvals, refusals, and erasures are committed to an append-only, hash-chained log signed with Ed25519 and ML-DSA post-quantum signatures, generating verifiable inclusion proofs [^evt-project-proposals-issue-79].
- **Protocol Mediation**: Operates as an MCP server, an MCP client pinning remote tool schemas by cryptographic digest, and an MCP gateway integrating with [agentgateway](../resources/agentgateway.md) and OpenID AuthZEN decision points [^evt-project-proposals-issue-79].

# Lifecycle History
Quilzo was proposed for AAIF Sandbox incubation in project-proposals issue #79 following public development since August 2026 [^evt-project-proposals-issue-79].

[^evt-project-proposals-issue-79]: https://github.com/aaif/project-proposals/issues/79
