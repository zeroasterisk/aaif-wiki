---
type: pattern
title: Attested Isolated Runtime Pattern
description: Hardware-enforced architectural pattern isolating the policy decision
  point and cryptographic signing inside a trusted execution environment while untrusted
  agent workloads remain outside.
resource: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/workstreams/design-patterns/DRAFT-attested-isolated-runtime.md
tags:
- security
- privacy
- tee
- attestation
- pattern
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:09:14.216832+00:00'
sources:
- id: evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb
  resource: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/workstreams/design-patterns/DRAFT-attested-isolated-runtime.md
  author: sagardashora
  last_modified: '2026-09-30T10:16:03-04:00'
---

# Overview
The Attested Isolated Runtime pattern isolates policy evaluation, signing key material, and audit evidence generation within a hardware-rooted Trusted Execution Environment (TEE) or confidential enclave while permitting agent workloads to execute on untrusted infrastructure.[^evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb] Also known as a TEE-isolated agent runtime, confidential agent execution, or an attested enclave gateway, the pattern addresses threat models where the infrastructure operator (controlling the host, hypervisor, or orchestrator) cannot be fully trusted by data owners and relying parties.[^evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb]

# Architecture / Specification
The pattern reconciles four distinct organizational roles across the execution boundary:[^evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb]
- **Data Owner:** Requires that sensitive inputs remain protected from disclosure and tampering during processing.
- **Agent Operator:** Deploys and manages the agent runtime while aiming for verifiability and adoptability.
- **Infrastructure Operator:** Hosts compute nodes, orchestrators, and hypervisors, and resides inside the threat model.
- **Relying Party:** External tools, peer agents, or regulatory auditors deciding whether to trust agent execution outputs without direct internal host access.

The core solution consists of four architectural mechanisms:[^evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb]
1. **Isolate Enforcement Outside the Agent:** The policy decision point (PDP) and policy enforcement point (PEP) reside inside a confidential computing enclave (e.g., AMD SEV-SNP, Intel SGX/TDX, or AWS Nitro Enclaves), leaving the general-purpose agent loop outside the TEE boundary.
2. **Internal Key Generation:** Signing keys are generated directly inside the enclave boundary and are never exported to host memory, cryptographically binding execution evidence to the measured hardware state.
3. **Policy Sealing and Attested Key Release:** Policy bundles are cryptographically sealed to enclave hardware measurements; decryption keys and input secrets are released only upon successful remote attestation appraisal.
4. **Per-Task Verifiable Evidence:** The isolated runtime emits a signed evidence record for each discrete unit of work, allowing relying parties to verify that execution conformed to stated policies without trusting the host OS or orchestrator.

# Related Patterns
This pattern complements runtime boundary controls such as [Approval Checkpoint](../patterns/approval-checkpoint.md) and [Kill Switch](../patterns/kill-switch.md), and provides the cryptographic substrate referenced by [Agentic AI Security Best Practices](../guidelines/agentic-ai-security-best-practices.md).

[^evt-wg-security-and-privacy-file-d74b6b55d493-0ef833eb]: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/workstreams/design-patterns/DRAFT-attested-isolated-runtime.md
