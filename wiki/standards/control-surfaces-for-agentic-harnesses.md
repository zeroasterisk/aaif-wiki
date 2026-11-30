---
type: standard
title: Control Surfaces for Agentic Harnesses
description: Interoperable administrative profile standardizing harness lifecycle
  event emission, external authorization checkpoints, and delegation controls.
resource: https://github.com/aaif/wg-security-and-privacy/pull/44
tags:
- security
- governance
- authorization
- harness
- authzen
- ocsf
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:27:04.926545+00:00'
sources:
- id: evt-wg-security-and-privacy-pr-44
  resource: https://github.com/aaif/wg-security-and-privacy/pull/44
  author: awfrazer
  last_modified: '2026-10-28T19:18:34+00:00'
- id: evt-wg-security-and-privacy-pr-45
  resource: https://github.com/aaif/wg-security-and-privacy/pull/45
  author: awfrazer
  last_modified: '2026-10-29T19:54:21+00:00'
---

# Overview

Control Surfaces for Agentic Harnesses is an interoperable profile specification establishing administrative boundaries, audit event emissions, and external authorization checkpoints for autonomous execution harnesses.[^evt-wg-security-and-privacy-pr-44] Developed under the [Security and Privacy Working Group](../working-groups/security-and-privacy.md), the profile bridges high-level security patterns with implementation contracts by composing OpenID AuthZEN for authorization decisions, Open Cybersecurity Schema Framework (OCSF) for event records, Agent Plugins portable hook names, and OAuth token exchange for delegation.[^evt-wg-security-and-privacy-pr-44] [^evt-wg-security-and-privacy-pr-45]

# Architecture / Specification

The profile defines normative contracts across client harnesses and external Policy Decision Points (PDPs):[^evt-wg-security-and-privacy-pr-44]

- **Lifecycle Event Emission**: Harnesses record structured administrative and execution lifecycle events using standard portable hook names from [Agent Plugins](../standards/agent-plugins.md) mapped to OCSF AI Agent Activity event classes.[^evt-wg-security-and-privacy-pr-44]
- **External Authorization Checkpoints**: Gating points invoke OpenID AuthZEN interfaces to evaluate execution viability before dispatching actions, implementing concrete [approval checkpoints](../patterns/approval-checkpoint.md) and runtime policy enforcement.[^evt-wg-security-and-privacy-pr-44]
- **Invocation Chain and Monotonic Narrowing**: Tracks an asserted invocation chain rooted in server-issued authority, enforcing monotonic privilege narrowing across subagents and per-subagent scope token issuance.[^evt-wg-security-and-privacy-pr-44]
- **Provenance and Integrity Labels**: Enforces session-wide metadata tagging (`untrusted` and `sensitive` labels) alongside `net:egress` scopes to enable external PDPs to evaluate the "Rule of Two" mandated in the [Agentic AI Security Best Practices](../guidelines/agentic-ai-security-best-practices.md).[^evt-wg-security-and-privacy-pr-44]
- **Resilience and Discovery**: Mandates administrator-pinned PDP discovery endpoints, strict request timeouts, and default `fail_closed_deny` behaviors on communication failure.[^evt-wg-security-and-privacy-pr-44]

# Lifecycle History

- **2026-11**: Submitted as profile draft v0.3 under the Security and Privacy Working Group design patterns workstream for WG review and adoption consideration.[^evt-wg-security-and-privacy-pr-44] [^evt-wg-security-and-privacy-pr-45]
- **Cross-WG Coordination**: Delegation-chain and token-exchange mechanics coordinate with the [Identity and Trust Working Group](../working-groups/identity-and-trust.md), while agent event classes interface with the [Observability and Traceability Working Group](../working-groups/observability-and-traceability.md).[^evt-wg-security-and-privacy-pr-44]

[^evt-wg-security-and-privacy-pr-44]: https://github.com/aaif/wg-security-and-privacy/pull/44
[^evt-wg-security-and-privacy-pr-45]: https://github.com/aaif/wg-security-and-privacy/pull/45
