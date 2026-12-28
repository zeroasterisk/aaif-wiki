---
type: guideline
title: Agentic AI Security Best Practices
description: Baseline architectural guidelines and controls covering secrets management,
  secure tool invocation, boundary isolation, and credential proxying for AI agents.
resource: https://github.com/aaif/wg-security-and-privacy/issues/59
tags:
- security
- best-practices
- credentials
- sandboxing
- isolation
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:22:33.486151+00:00'
sources:
- id: evt-wg-security-and-privacy-issue-59
  resource: https://github.com/aaif/wg-security-and-privacy/issues/59
  author: duolaAmengweb3
  last_modified: '2026-12-14T07:07:34+00:00'
---

# Overview
The Agentic AI Security Best Practices guideline defines foundational security controls and architectural patterns for hosting, executing, and integrating autonomous agents within enterprise and local environments [^evt-wg-security-and-privacy-issue-59]. Curated by the [Security and Privacy Working Group](../working-groups/security-and-privacy.md), the guide articulates defense-in-depth principles spanning workload identity, tool boundary enforcement, and credential isolation [^evt-wg-security-and-privacy-issue-59].

A critical focus is mitigating prompt injection and confused deputy vulnerabilities by ensuring that raw credentials and sensitive API tokens remain inaccessible to language models and agent execution contexts [^evt-wg-security-and-privacy-issue-59].

# Architecture / Specification

## Secrets Management Patterns
The guideline categorizes agent secret handling into four architectural patterns [^evt-wg-security-and-privacy-issue-59]:
1. **Short-Lived Workload Identity**: Preferred for cloud container and cluster deployments using OpenID Connect (OIDC) federation, mutual TLS, and dynamic token exchange.
2. **Ephemeral Dynamic Vault Leases**: Runtime injection of short-lived credentials generated on-demand by enterprise secrets engines with automated time-to-live expiration.
3. **Origin-Scoped Local Credential Proxies**: Primary control for local-first and developer-workstation agents (such as desktop coding CLIs or local MCP hosts) where cluster workload identity is unavailable [^evt-wg-security-and-privacy-issue-59]. Rather than exposing static keys to agent environment variables or prompt context, requests route through a local out-of-band proxy that injects credentials exclusively for allowlisted destinations [^evt-wg-security-and-privacy-issue-59].
4. **Network-Layer Token Injection**: Edge proxy and gateway mediation injecting upstream bearer tokens for legacy tools incapable of direct identity federation.

## Workstation Credential Proxy Architecture
In local-first environments, third-party SaaS integrations frequently rely on static API tokens. To prevent prompt injection from exfiltrating raw credentials, the local proxy pattern enforces three strict operational constraints [^evt-wg-security-and-privacy-issue-59]:
- **Origin Allowlisting**: Enforces strict destination domain and connector verification, dropping calls directed toward unrecognized endpoints [^evt-wg-security-and-privacy-issue-59].
- **Method and Path Scoping**: Restricts tool calls to designated HTTP verbs and REST/RPC path patterns, blocking unauthorized administrative operations [^evt-wg-security-and-privacy-issue-59].
- **Kill-Switch and Revocation**: Provides immediate local and remote revocation triggers to disable compromised connectors without restarting the workstation host [^evt-wg-security-and-privacy-issue-59].

## Decision Framework: Blast Radius by Pattern
Evaluating secrets management patterns against exposure windows and blast radius [^evt-wg-security-and-privacy-issue-59]:
- **Cloud Workload Identity**: Zero static secret exposure; blast radius bounded by OIDC IAM role boundaries and short token lifetimes.
- **Origin-Scoped Credential Proxy**: Zero raw secret exposure to model or prompt context; live proxy abuse is strictly bounded to allowlisted origins, scoped actions, and rate/budget caps until the route is revoked [^evt-wg-security-and-privacy-issue-59].
- **Static Process Environment Variables**: Severe exposure risk; prompt injection allows arbitrary exfiltration, granting broad lateral movement across all systems accessible via the leaked key.

# Lifecycle History
Issue #59 in the Security and Privacy Working Group expanded Section 2 of the guide, formalizing origin-scoped local credential proxies as a primary workstation pattern rather than merely a legacy mitigation [^evt-wg-security-and-privacy-issue-59].

# References
- [Security and Privacy Working Group](../working-groups/security-and-privacy.md)
- [agentgateway](../resources/agentgateway.md)
- [Kill-Switch Pattern](../patterns/kill-switch.md)
- [Inherited Security Floor Pattern](../patterns/inherited-security-floor.md)

[^evt-wg-security-and-privacy-issue-59]: https://github.com/aaif/wg-security-and-privacy/issues/59
