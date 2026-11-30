---
type: pattern
title: Kill Switch
description: Architectural control plane pattern establishing an independent, out-of-band
  containment loop to immediately halt agent execution and revoke credentials.
resource: https://github.com/aaif/wg-security-and-privacy/blob/dae0a06fe4da39524d05fdc6cd7a63acf60f3c64/meeting-notes/2026-10-27.md
tags:
- security
- runtime-governance
- containment
- identity
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:28:52.597540+00:00'
sources:
- id: evt-wg-security-and-privacy-file-faf61688d774-51e9e85a
  resource: https://github.com/aaif/wg-security-and-privacy/blob/dae0a06fe4da39524d05fdc6cd7a63acf60f3c64/meeting-notes/2026-10-27.md
  author: Marc Molas Carol
  last_modified: '2026-11-01T19:18:57-05:00'
- id: evt-wg-security-and-privacy-pr-46
  resource: https://github.com/aaif/wg-security-and-privacy/pull/46
  author: MarcMolas
  last_modified: '2026-11-02T00:18:58+00:00'
---

# Overview
The Kill Switch pattern provides an out-of-band administrative control plane capable of terminating autonomous agent execution loops and revoking delegated operational credentials during runtime anomalies or security violations [^evt-wg-security-and-privacy-file-faf61688d774-51e9e85a]. Operating independently of the agent's primary reasoning harness, it guarantees that containment actions execute reliably even if an agent's internal control loop is compromised or unresponsive.

# Architecture / Specification
The kill switch pattern operates across runtime execution containment and credential revocation layers [^evt-wg-security-and-privacy-file-faf61688d774-51e9e85a].

## Execution Halting vs. Credential Revocation
While runtime sandboxing halts local processes, open-network containment requires revoking the agent's delegated authority across distributed verifiers and upstream service endpoints [^evt-wg-security-and-privacy-file-faf61688d774-51e9e85a]:
1. **Runtime Interception**: The local harness or container hypervisor terminates the agent process, closes active tool sessions, and severs network sockets.
2. **Credential Invalidation**: Decentralized or federated identity tokens issued to the agent are invalidated to prevent upstream tool calls and service access [^evt-wg-security-and-privacy-pr-46].

## Revocation Paths and Propagation
In open-network environments where centralized enterprise identity providers cannot mediate all external interactions, identity protocols establish multi-tier revocation paths [^evt-wg-security-and-privacy-file-faf61688d774-51e9e85a]:
- **Autonomous Self-Revocation**: The agent runtime itself initiates revocation upon detecting internal state corruption or safety policy breaches.
- **User / Operator Revocation**: The human principal uses an out-of-band revocation credential to publish a kill signal.
- **Identity Cascade Revocation**: Invalidation of the principal's master credential automatically invalidates all subordinate agent delegations.
- **Issuer Status Emergency Root**: The credential issuer publishes an emergency status root invalidating entire credential cohorts.

## Synchronization and Ledger Resilience
Protocols such as OpenID Continuous Access Evaluation Profile (CAEP), the Shared Signals Framework (SSF), and RFC 7009 token revocation rely on reachable authorization servers and DNS infrastructure [^evt-wg-security-and-privacy-file-faf61688d774-51e9e85a]. When agent operations span open networks across multiple administrative boundaries, public ledgers provide tamper-evident, decentralized replication of revocation state, ensuring containment remains verifiable despite hyperscaler partitions or DNS failures [^evt-wg-security-and-privacy-file-faf61688d774-51e9e85a]. Conformance testing demonstrates propagation bounds where verifiers refuse revoked credentials within tens of seconds [^evt-wg-security-and-privacy-file-faf61688d774-51e9e85a].

# References
- [../working-groups/security-and-privacy.md](../working-groups/security-and-privacy.md)
- [../working-groups/identity-and-trust.md](../working-groups/identity-and-trust.md)
- [../patterns/attested-isolated-runtime.md](../patterns/attested-isolated-runtime.md)

[^evt-wg-security-and-privacy-file-faf61688d774-51e9e85a]: https://github.com/aaif/wg-security-and-privacy/blob/dae0a06fe4da39524d05fdc6cd7a63acf60f3c64/meeting-notes/2026-10-27.md
[^evt-wg-security-and-privacy-pr-46]: https://github.com/aaif/wg-security-and-privacy/pull/46
