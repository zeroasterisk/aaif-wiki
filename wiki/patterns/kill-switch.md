---
type: pattern
title: Kill Switch Pattern
description: Architectural control plane pattern establishing out-of-band containment
  loops and cryptographic revocation of agent identity and authority.
resource: https://github.com/aaif/wg-identity-and-trust/pull/34
tags:
- security
- patterns
- identity
- revocation
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:46:43.453972+00:00'
sources:
- id: evt-wg-identity-and-trust-pr-34
  resource: https://github.com/aaif/wg-identity-and-trust/pull/34
  author: tejaduggaraju
  last_modified: '2026-12-03T08:20:23+00:00'
---

# Overview

The Kill Switch pattern establishes independent, out-of-band control channels capable of terminating agent execution, revoking delegated authorities, or invalidating agent identity without requiring the target agent's cooperation [^evt-wg-identity-and-trust-pr-34].

Reference architecture experimentation demonstrates that kill-switch mechanisms must separate the revocation of authority delegations from the revocation of the agent identity itself [^evt-wg-identity-and-trust-pr-34]. Furthermore, operational enforcement depends heavily on observation vantages: while advisory dispatch builders may refuse revoked agent actions immediately, public resolution layers may experience propagation latencies before showing revoked status [^evt-wg-identity-and-trust-pr-34].

# Architecture / Specification

The kill-switch architecture isolates control planes from normal agent operation:

- **Out-of-Band Revocation**: Revocation is triggered directly by the accountable principal or designated safety monitor without relying on agent runtime cooperation [^evt-wg-identity-and-trust-pr-34].
- **Decoupled Revocation Objects**: Revocation operates across multiple discrete levels, distinguishing between narrow task delegations and root identity lifecycles [^evt-wg-identity-and-trust-pr-34].
- **Observation Point Dependencies**: Revocation time bounds vary across system tiers; immediate refusal at builder or gateway layers must be distinguished from propagation delays across distributed resolvers [^evt-wg-identity-and-trust-pr-34].
- **Cryptographic Invalidation**: Cryptographic session tokens, hardware-bound keys, or on-chain authorization records are revoked to prevent downstream tool or transaction execution [^evt-wg-identity-and-trust-pr-34].

# Lifecycle History

Explored across the Security & Privacy and Identity & Trust Working Groups, the pattern was empirically evaluated via PR #34 on the Apex Fusion Vector mainnet, verifying unilateral principal revocation and highlighting resolver latency dynamics [^evt-wg-identity-and-trust-pr-34].

# References

- [../standards/agent-identity-primitives.md](../standards/agent-identity-primitives.md)
- [../working-groups/identity-and-trust.md](../working-groups/identity-and-trust.md)
- [../working-groups/security-and-privacy.md](../working-groups/security-and-privacy.md)

[^evt-wg-identity-and-trust-pr-34]: https://github.com/aaif/wg-identity-and-trust/pull/34
