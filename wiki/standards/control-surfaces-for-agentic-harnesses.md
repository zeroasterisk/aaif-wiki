---
type: standard
title: Control Surfaces for Agentic Harnesses
description: Client profile standardizing lifecycle events, Policy Enforcement Points,
  and authorization checkpoints between agent harnesses, gateways, and execution sandboxes.
resource: https://github.com/aaif/wg-security-and-privacy/blob/eac16ff39ccf42cf6026ca0ba59d9cf04d0d8256/reporting/2026-11-report.md
tags:
- standard
- security
- harness
- authzen
- authorization
- pdp-pep
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:25:09.013546+00:00'
sources:
- id: evt-wg-security-and-privacy-file-a2d4439398c4-68018c5f
  resource: https://github.com/aaif/wg-security-and-privacy/blob/eac16ff39ccf42cf6026ca0ba59d9cf04d0d8256/reporting/2026-11-report.md
  author: Alex Frazer
  last_modified: '2026-12-21T10:19:37-05:00'
---

# Overview
Control Surfaces for Agentic Harnesses is an architectural profile defining standardized lifecycle events, authorization checkpoints, and telemetry hooks exposed by agent execution runtimes.[^evt-wg-security-and-privacy-file-a2d4439398c4-68018c5f] Originating in the Security and Privacy Working Group (../working-groups/security-and-privacy.md), the profile harmonizes interaction contracts between Policy Decision Points (PDP) and Policy Enforcement Points (PEP) across agent harnesses, gateways, identity providers, and containerized sandboxes.[^evt-wg-security-and-privacy-file-a2d4439398c4-68018c5f]

# Architecture / Specification
The specification establishes interoperability across four complementary industry standards:
- **Authorization Evaluation**: Binds authorization checks to OpenID AuthZEN protocols to evaluate runtime permissions before tool or delegation dispatch.[^evt-wg-security-and-privacy-file-a2d4439398c4-68018c5f]
- **Hook Alignment**: Adopts lifecycle hook naming conventions established by ../standards/agent-plugins.md to intercept tool execution, prompt compilation, and state transitions.[^evt-wg-security-and-privacy-file-a2d4439398c4-68018c5f]
- **Security Telemetry**: Maps audit and execution logs to the Open Cybersecurity Schema Framework (OCSF) for uniform ingestion by security information and event management systems.[^evt-wg-security-and-privacy-file-a2d4439398c4-68018c5f]
- **Delegation Exchange**: Employs RFC 8693 OAuth 2.0 Token Exchange to propagate delegated authority and contextual scopes across subagent boundaries.[^evt-wg-security-and-privacy-file-a2d4439398c4-68018c5f]

# Lifecycle History
Introduced in November 2026 as PR #45 by Alex Frazer in the Security and Privacy Working Group, the profile initiated broader Technical Committee discussions regarding unowned cross-cutting governance boundaries, notably emergency ../patterns/kill-switch.md triggers and multi-tier delegation chains.[^evt-wg-security-and-privacy-file-a2d4439398c4-68018c5f]

# References
- [WG Security & Privacy PR #45: Control Surfaces Profile](https://github.com/aaif/wg-security-and-privacy/pull/45)

[^evt-wg-security-and-privacy-file-a2d4439398c4-68018c5f]: https://github.com/aaif/wg-security-and-privacy/blob/eac16ff39ccf42cf6026ca0ba59d9cf04d0d8256/reporting/2026-11-report.md
