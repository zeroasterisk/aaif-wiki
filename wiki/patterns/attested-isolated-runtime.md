---
type: pattern
title: Attested Isolated Runtime
description: Architectural pattern isolating policy decision points and evidence signing
  inside hardware trusted execution environments while maintaining untrusted agent
  execution externally.
resource: https://github.com/aaif/wg-security-and-privacy/pull/11
tags:
- security
- confidential-computing
- tee
- attestation
- pdp
- zero-trust
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T09:46:42.627341+00:00'
sources:
- id: evt-wg-security-and-privacy-pr-11
  resource: https://github.com/aaif/wg-security-and-privacy/pull/11
  author: imran-siddique
  last_modified: '2026-08-17T19:17:48+00:00'
---

# Overview

The Attested Isolated Runtime pattern isolates the policy decision point (PDP) and cryptographic evidence signing mechanisms inside a hardware-enforced Trusted Execution Environment (TEE) or secure boundary, deliberately keeping the agent execution engine outside the trust boundary [^evt-wg-security-and-privacy-pr-11]. In agentic deployments where infrastructure operators or intermediate network fabrics sit within the threat model, runtime trust is anchored in remote cryptographic attestation rather than operator guarantees [^evt-wg-security-and-privacy-pr-11]. By decoupling policy enforcement from the non-deterministic and prompt-injection-vulnerable agent loop, this architecture ensures that context release and tool execution authority remain bound to verified workload measurements and cryptographic appraisals [^evt-wg-security-and-privacy-pr-11].

# Architecture / Specification

The pattern requires four foundational architectural constraints to establish verifiable isolation [^evt-wg-security-and-privacy-pr-11]:

1. **Policy Enforcement Isolation:** The policy decision point and cryptographic signing engine execute within the hardware isolation boundary, while the agent runtime resides outside. Because agent software continuously ingests attacker-controlled or untrusted prompt input, enclosing the agent inside the enclave would unnecessarily expand the Trusted Computing Base (TCB) with components prone to subversion [^evt-wg-security-and-privacy-pr-11].
2. **Internal Key Generation:** Cryptographic signing keys must be generated inside the isolated boundary and bound to the enclave's attestation identity, ensuring private key material is never exposed to the host operating system or external inspection [^evt-wg-security-and-privacy-pr-11].
3. **Measured Policy Sealing:** Security policies and tool governance bundles are sealed to the enclave's measurement registers. Release of sensitive credentials or decrypted context is gated strictly on successful remote appraisal of these measurements [^evt-wg-security-and-privacy-pr-11].
4. **Per-Unit-of-Work Appraisal:** An independent verifier appraises cryptographically signed evidence for each discrete workload execution before issuing scoped execution tokens or authorising tool interactions [^evt-wg-security-and-privacy-pr-11].

The specification supports heterogeneous confidential computing architectures including AMD SEV-SNP, Intel TDX, ARM CCA, NVIDIA GPU Confidential Computing, and TPM 2.0 roots of trust [^evt-wg-security-and-privacy-pr-11]. To facilitate local development, CI validation, and conformance testing across environments lacking specialized silicon, the pattern also accommodates a conformant software-only mode [^evt-wg-security-and-privacy-pr-11]. Architectural alignments include RFC 9334 (RATS Architecture), RFC 9711, RFC 8747, and IETF SCITT standards [^evt-wg-security-and-privacy-pr-11].

# Lifecycle History

Initial draft specification authored by Sagar and proposed within the [Security and Privacy Working Group](../working-groups/security-and-privacy.md) via PR #11 to anchor privacy-preserving execution deliverables [^evt-wg-security-and-privacy-pr-11]. Key design questions under ongoing WG deliberation include formal boundary placement of agent logic, determining the measured artifact set across static prompts and dynamic memory, and establishing shared assurance tiers in alignment with the [Identity and Trust Working Group](../working-groups/identity-and-trust.md) [^evt-wg-security-and-privacy-pr-11]. Related enforcement patterns include the [Proposal-Execution Split](../patterns/proposal-execution-split.md) and verifiable logging defined under [Open Agent Trace](../standards/trace.md).

[^evt-wg-security-and-privacy-pr-11]: https://github.com/aaif/wg-security-and-privacy/pull/11
