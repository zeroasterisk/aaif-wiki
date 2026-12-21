---
type: pattern
title: Attested Isolated Runtime
description: Architectural security pattern isolating policy enforcement and evidence
  signing inside hardware trusted execution environments while leaving agent execution
  outside the enclave.
resource: https://github.com/aaif/wg-security-and-privacy/pull/11
tags:
- security
- confidential-computing
- tee
- attestation
- patterns
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:20:00.656263+00:00'
sources:
- id: evt-wg-security-and-privacy-pr-11
  resource: https://github.com/aaif/wg-security-and-privacy/pull/11
  author: imran-siddique
  last_modified: '2026-08-17T19:17:48+00:00'
---

# Overview
The Attested Isolated Runtime pattern secures agentic deployments where infrastructure operators sit inside the threat model by relocating the policy decision point and evidence signer into a hardware-isolated environment.[^evt-wg-security-and-privacy-pr-11] Rather than attempting to encapsulate non-deterministic model inference or untrusted context within the enclave, the architecture strictly limits the trusted computing base to the deterministic governance layer, gating access and action authorization on independent appraisal.[^evt-wg-security-and-privacy-pr-11]

Under this model, agent code remains outside the trust boundary because agents routinely process untrusted, attacker-controlled inputs; enclosing agent execution inside a Trusted Execution Environment (TEE) would unnecessarily expand the trusted computing base with the component most susceptible to subversion.[^evt-wg-security-and-privacy-pr-11]

# Architecture / Specification
The pattern mandates four core architectural elements to guarantee integrity without overextending enclave boundaries:[^evt-wg-security-and-privacy-pr-11]

1. **Enforcement Point Isolation**: The Policy Decision Point (PDP) and cryptographic evidence signer run within a hardware-isolated enclave, while agent reasoning and tooling remain in the untrusted host environment.[^evt-wg-security-and-privacy-pr-11]
2. **Internal Key Generation**: Cryptographic signing keys are generated inside the enclave boundary and bound to the hardware measurement, ensuring evidence cannot be forged by host processes.[^evt-wg-security-and-privacy-pr-11]
3. **Policy Sealing and Conditional Release**: Authorization policies and sensitive credentials are cryptographically sealed to specific measurement digests and released only upon successful attestation appraisal.[^evt-wg-security-and-privacy-pr-11]
4. **Per-Unit-of-Work Verification**: An independent verifier appraises signed evidence records for each unit of work before sensitive data release or tool execution occurs.[^evt-wg-security-and-privacy-pr-11]

### Target Architectures and Standards
The specification is vendor-neutral, providing compatibility across AMD SEV-SNP, Intel TDX, ARM CCA, NVIDIA GPU confidential computing, and TPM 2.0 implementations, alongside a software-only fallback mode for testing and development environments.[^evt-wg-security-and-privacy-pr-11] Conformance aligns with established specifications including RFC 9334 (RATS), RFC 9711, RFC 8747, IETF SCITT, and SLSA provenance requirements.[^evt-wg-security-and-privacy-pr-11]

### Trade-offs and Open Questions
The architecture explicitly recognizes operational limitations, including side-channel exposure, prompt injection susceptibility of external agents, availability risks from verifier dependencies, and measurement churn during frequent prompt or policy updates.[^evt-wg-security-and-privacy-pr-11] Active discussion within [WG Security and Privacy](../working-groups/security-and-privacy.md) focuses on three unsettled questions:
- Validating the exclusion of agent code from the trust boundary.[^evt-wg-security-and-privacy-pr-11]
- Defining the exact boundary of the measured artifact set, specifically regarding whether dynamic memory state and retrieved context belong in measurements alongside system prompts, policy bundles, and model weight digests.[^evt-wg-security-and-privacy-pr-11]
- Establishing a shared assurance vocabulary (signed, attested, and transparency-anchored) coordinated with the [Identity and Trust WG](../working-groups/identity-and-trust.md).[^evt-wg-security-and-privacy-pr-11]

# Lifecycle History
- **Draft v0.1**: Initial design pattern proposed in WG Security and Privacy pull request #11 by Opaque Systems, detailing confidential computing requirements and TEE boundary splits.[^evt-wg-security-and-privacy-pr-11]

[^evt-wg-security-and-privacy-pr-11]: https://github.com/aaif/wg-security-and-privacy/pull/11
