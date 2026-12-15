---
type: guideline
title: Agentic AI Security Best Practices
description: Practitioner security guidance detailing secrets elimination, MCP and
  tool invocation defense, skill vetting, and local credential proxy patterns.
resource: https://github.com/aaif/wg-security-and-privacy/issues/59
tags:
- security
- secrets-management
- proxy
- prompt-injection
- workstations
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T08:07:49.453547+00:00'
sources:
- id: evt-wg-security-and-privacy-issue-59
  resource: https://github.com/aaif/wg-security-and-privacy/issues/59
  author: duolaAmengweb3
  last_modified: '2026-12-14T07:07:34+00:00'
---

# Overview

The Agentic AI Security Best Practices guide establishes operational and architectural controls for securing autonomous agents, tool invocations, and runtime environments.[^evt-wg-security-and-privacy-issue-59] It provides practitioners with concrete implementation strategies to mitigate prompt injection, prevent lateral credential movement, and enforce principle-of-least-privilege boundaries across heterogeneous environments.[^evt-wg-security-and-privacy-issue-59]

In addition to cloud workload identity federation, the guidance addresses developer workstations and local-first runtimes where cluster OpenID Connect (OIDC) is absent and external services rely on static keys or OAuth tokens.[^evt-wg-security-and-privacy-issue-59]

# Architecture / Specification

## Secrets Management Patterns

The specification defines tiered patterns for managing sensitive credentials across agent lifecycle boundaries:[^evt-wg-security-and-privacy-issue-59]

1. **Cloud Workload Identity**: Eliminates static API keys in cluster environments by federating ephemeral OIDC tokens directly into target infrastructure.
2. **Dynamic Vault Generation**: Issues short-lived, single-purpose credentials bounded by task time-to-live.
3. **Origin-Scoped Credential Proxies**: In workstation or local-first agent runtimes (such as desktop Model Context Protocol hosts or coding CLIs), capability-scoped network proxies serve as primary security controls.[^evt-wg-security-and-privacy-issue-59] The agent process invokes named connectors or issues outbound requests through the local proxy, which injects credentials out-of-band only for allowlisted origins and approved methods.[^evt-wg-security-and-privacy-issue-59] Because the agent process never accesses plaintext secrets, prompt injection attacks cannot exfiltrate raw credentials.[^evt-wg-security-and-privacy-issue-59]

## Blast Radius and Containment Framework

When deploying credential proxies on workstations, implementers must enforce strict controls to prevent confused-deputy exploitation:[^evt-wg-security-and-privacy-issue-59]

- **Strict Origin and Path Allowlists**: Restrict proxy authorization to explicit target domains, API routes, and HTTP methods.[^evt-wg-security-and-privacy-issue-59]
- **Rate and Budget Caps**: Impose hard ceilings on transaction count, monetary spend, and request velocity to bound exposure window.[^evt-wg-security-and-privacy-issue-59]
- **Revocation Hooks**: Provide immediate containment via integration with external [kill-switch](../patterns/kill-switch.md) mechanisms to revoke connector routes upon anomalous behavior detection.[^evt-wg-security-and-privacy-issue-59]

# References

- [Security Best Practices Workstation Credential Proxy Discussion](https://github.com/aaif/wg-security-and-privacy/issues/59)[^evt-wg-security-and-privacy-issue-59]

[^evt-wg-security-and-privacy-issue-59]: https://github.com/aaif/wg-security-and-privacy/issues/59
