---
type: pattern
title: Attested Isolated Runtime
description: Architectural security pattern isolating policy enforcement and evidence
  signing inside hardware trust roots to verify agent behavior on untrusted infrastructure.
resource: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/workstreams/design-patterns/DRAFT-attested-isolated-runtime.md
tags:
- pattern
- security
- tee
- confidential-computing
- attestation
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:41:51.201566+00:00'
sources:
- id: evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb
  resource: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/workstreams/design-patterns/DRAFT-attested-isolated-runtime.md
  author: sagardashora
  last_modified: '2026-09-30T10:16:03-04:00'
---

# Overview

The Attested Isolated Runtime pattern (also termed TEE-isolated agent runtime or confidential agent execution) isolates policy enforcement, key generation, and evidence signing inside hardware trusted execution environments (TEEs) [^evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb]. It enables relying parties to verify that an agent complied with contractual or regulatory constraints even when executed on untrusted host infrastructure [^evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb].

# Architecture / Specification

The pattern establishes an architectural boundary across four distinct organizational roles: Data Owner, Agent Operator, Infrastructure Operator, and Relying Party [^evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb]. It applies specifically when the Infrastructure Operator is included within the system's threat model [^evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb].

### Deficiencies of Software-Only Controls
Placing policy engines and audit logging in the same operating system privilege domain as the agent leaves several properties unverifiable [^evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb]:
- **Unprovable Policy:** A host operator with administrative access can swap policy bundles without detection from inside the trust domain [^evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb].
- **In-Memory Tampering:** Vulnerabilities in the host or evaluator dependencies allow evaluation verdicts to be mutated in memory while recording compliant log entries [^evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb].
- **Fate-Shared Audit Trails:** Possessors of host signing keys can fabricate valid historical logs after the fact [^evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb].

### Four-Part Enclave Architecture
1. **Isolate Enforcement:** Position the Policy Enforcement Point inside the hardware enclave while keeping non-critical agent execution external [^evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb].
2. **In-Enclave Key Generation:** Generate signing keys directly inside the enclave and bind execution evidence to the attested key [^evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb].
3. **Measured Policy Sealing:** Seal policy bundles to enclave hardware measurements, decrypting secrets only upon successful attestation appraisal [^evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb].
4. **Verifiable Evidence Emission:** Emit tamper-evident evidence records per execution unit for independent verification by relying parties [^evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb].

Emergency containment and credential invalidation are coordinated using the [Kill Switch Pattern](../patterns/kill-switch.md) [^evt-wg-security-and-privacy-file-d2691d0f1f64-8e9abf01].

[^evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb]: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/workstreams/design-patterns/DRAFT-attested-isolated-runtime.md
