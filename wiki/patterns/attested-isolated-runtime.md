---
type: pattern
title: Attested Isolated Runtime
description: Architectural security pattern isolating policy enforcement and evidence
  signing inside hardware trusted execution environments to secure agent workflows
  on untrusted host infrastructure.
resource: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/workstreams/design-patterns/DRAFT-attested-isolated-runtime.md
tags:
- security
- privacy
- tee
- attestation
- confidential-computing
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:29:25.785199+00:00'
sources:
- id: evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb
  resource: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/workstreams/design-patterns/DRAFT-attested-isolated-runtime.md
  author: sagardashora
  last_modified: '2026-09-30T10:16:03-04:00'
- id: evt-wg-security-and-privacy-pr-26
  resource: https://github.com/aaif/wg-security-and-privacy/pull/26
  author: sagardashora
  last_modified: '2026-09-30T14:16:03+00:00'
---

# Overview
The Attested Isolated Runtime pattern isolates security policy decision points, cryptographic signing keys, and audit logging inside a hardware-rooted Trusted Execution Environment (TEE) while allowing non-deterministic agent workflows to execute outside the enclave boundary.[^evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb] Also designated as confidential agent execution or an attested enclave gateway, this pattern ensures that policy evaluation, audit evidence, and data-release gates remain verifiable when infrastructure operators, hypervisors, or orchestrators sit inside the threat model.[^evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb]

# Architecture / Specification
The pattern mediates between four distinct organizational roles with diverging trust boundaries: the data owner, the agent operator, the infrastructure operator, and external relying parties such as peer agents, tools, or auditors.[^evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb] In software-only environments where enforcement points and agent code share an operating system, in-memory state manipulation, unprovable policy bundle replacement, and retroactive audit log rewriting cannot be detected by relying parties.[^evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb]

The architecture defines four foundational implementation requirements:[^evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb]
1. **Enforcement Point Isolation:** Policy decision points (PDP) and policy enforcement points (PEP) run inside hardware-isolated enclaves (e.g., AMD SEV-SNP, Intel SGX/TDX, AWS Nitro Enclaves, or Arm CCA), minimizing the trusted computing base by leaving the agent runtime outside.
2. **In-Enclave Key Generation and Evidence Binding:** Cryptographic signing keys are generated strictly inside the enclave and bound to hardware measurement registers, ensuring evidence signing keys cannot be extracted by the host.
3. **Policy Sealing and Appraisal-Gated Release:** Decryption keys and policy definitions remain sealed to hardware measurements, releasing sensitive prompt and memory context only upon successful remote attestation appraisal.
4. **Per-Work-Unit Verifiable Evidence:** The enclave generates tamper-evident action records per task, allowing remote relying parties to independently appraise measurements and signatures.

# Lifecycle History
Developed as the initial privacy-preserving execution pattern within the [Security and Privacy Working Group](../working-groups/security-and-privacy.md) design patterns workstream, the draft was merged into the catalog via PR #26.[^evt-wg-security-and-privacy-pr-26][^evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb] It operates alongside runtime governance patterns including [Approval Checkpoint](approval-checkpoint.md) and [Kill Switch](kill-switch.md).[^evt-wg-security-and-privacy-pr-26]

# References
- [Security and Privacy Design Patterns Catalog](../resources/security-and-privacy-design-patterns-catalog.md)
- [Approval Checkpoint](approval-checkpoint.md)
- [Kill Switch](kill-switch.md)
- [Evidence Record Specification](../standards/evidence-record-spec.md)

[^evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb]: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/workstreams/design-patterns/DRAFT-attested-isolated-runtime.md
[^evt-wg-security-and-privacy-pr-26]: https://github.com/aaif/wg-security-and-privacy/pull/26
