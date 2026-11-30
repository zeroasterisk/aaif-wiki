---
type: working-group
title: Attestation and Evidence Working Group
description: Cross-cutting AAIF working group establishing standards, evidence classes,
  and witness models for independent verification of agent behavior.
resource: https://github.com/aaif/wg-security-and-privacy/blob/dae0a06fe4da39524d05fdc6cd7a63acf60f3c64/meeting-notes/2026-10-27.md
tags:
- attestation
- evidence
- working-group
- verification
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:28:52.597540+00:00'
sources:
- id: evt-wg-security-and-privacy-file-faf61688d774-51e9e85a
  resource: https://github.com/aaif/wg-security-and-privacy/blob/dae0a06fe4da39524d05fdc6cd7a63acf60f3c64/meeting-notes/2026-10-27.md
  author: Marc Molas Carol
  last_modified: '2026-11-01T19:18:57-05:00'
---

# Overview
The Attestation and Evidence Working Group establishes vendor-neutral standards, evidence taxonomies, and cryptographic verification frameworks for agent runtime behavior [^evt-wg-security-and-privacy-file-faf61688d774-51e9e85a]. The working group addresses how autonomous agent execution trails, context graphs, and action records can be witnessed, anchored, and independently reconciled against operational claims.

# Architecture / Specification
The group's technical scope intersects several core AAIF initiatives:
- **Runtime Attestation and Replayability**: Evaluating architectures such as CIGAR (Context Intelligence Graph Agentic Runtime) and the Agent Action Capsule, which generate Merkle trees of execution states to guarantee replayability and immutability [^evt-wg-security-and-privacy-file-faf61688d774-51e9e85a].
- **Decentralized Anchoring**: Integrating decentralized consensus networks and standards (such as HCS-27) for trustless Merkle root anchoring without centralized point-of-failure risks [^evt-wg-security-and-privacy-file-faf61688d774-51e9e85a].
- **Cross-Cutting Witness Models**: Defining evidence classes across quality, safety, security, and identity, coordinating closely with [../working-groups/observability-and-traceability.md](../working-groups/observability-and-traceability.md) and [../working-groups/security-and-privacy.md](../working-groups/security-and-privacy.md) [^evt-wg-security-and-privacy-file-faf61688d774-51e9e85a].

# Lifecycle History
In late October 2026, AAIF leadership approved a 90-day pilot for the Attestation and Verification working group to define its operational scope and structural integration across foundation bodies [^evt-wg-security-and-privacy-file-faf61688d774-51e9e85a]. A foundational proposal combining CIGAR, the Agent Action Capsule, and Trace was staged to formalize agent behavior verification [^evt-wg-security-and-privacy-file-faf61688d774-51e9e85a].

# References
- [../standards/evidence-record-spec.md](../standards/evidence-record-spec.md)
- [../patterns/attested-isolated-runtime.md](../patterns/attested-isolated-runtime.md)
- [../working-groups/security-and-privacy.md](../working-groups/security-and-privacy.md)
- [../working-groups/observability-and-traceability.md](../working-groups/observability-and-traceability.md)

[^evt-wg-security-and-privacy-file-faf61688d774-51e9e85a]: https://github.com/aaif/wg-security-and-privacy/blob/dae0a06fe4da39524d05fdc6cd7a63acf60f3c64/meeting-notes/2026-10-27.md
