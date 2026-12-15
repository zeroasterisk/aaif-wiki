---
type: standard
title: agentic-resource-discovery
description: Decentralized discovery and verification specification enabling agents
  to resolve, verify, and bind to capabilities, tool surfaces, and trust metadata.
resource: https://github.com/aaif/wg-identity-and-trust/issues/11
tags:
- discovery
- standards
- identity
- trust
- metadata
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:30:58.505409+00:00'
sources:
- id: evt-wg-identity-and-trust-issue-11
  resource: https://github.com/aaif/wg-identity-and-trust/issues/11
  author: andreibesleaga
  last_modified: '2026-10-01T08:42:42+00:00'
---

# Overview

`standards/agentic-resource-discovery` specifies decentralized mechanisms enabling autonomous agents and client harnesses to discover, resolve, and validate endpoints, capabilities, and trust-relevant publisher metadata.[^evt-wg-identity-and-trust-issue-11]

# Architecture / Specification

- **Pre-Connection Discovery**: Evaluates static discovery profiles that allow clients to inspect published surfaces and operational claims before establishing live protocol connections.[^evt-wg-identity-and-trust-issue-11]
- **Digest-Bound Knowledge Link Sets**: Explores additive integration with server cards (such as MCP SEP-2127) via an RFC 9264 link set endpoint at `/.well-known/knowledge-linkset` served as `application/linkset+json`.[^evt-wg-identity-and-trust-issue-11]
- **Integrity Attributes**: Leverages RFC 9530 `sha-256` digests formatted in RFC 9651 Byte Sequence syntax to enable transport-independent client verification of target artifacts prior to parsing.[^evt-wg-identity-and-trust-issue-11]
- **Federation Boundaries**: Requires reciprocal naming for peer node federation and enforces explicit untrusted attribution markers on cross-node imported metadata.[^evt-wg-identity-and-trust-issue-11]

# Lifecycle History

- Raised in [working-groups/identity-and-trust](../working-groups/identity-and-trust.md) Issue #11 as a proposed bridge between endpoint server cards and verifiable knowledge discovery link sets.[^evt-wg-identity-and-trust-issue-11]

# References

- Identity foundation: [agent-identity-primitives](./agent-identity-primitives.md)
- Working group remit: [working-groups/identity-and-trust](../working-groups/identity-and-trust.md)

[^evt-wg-identity-and-trust-issue-11]: https://github.com/aaif/wg-identity-and-trust/issues/11
