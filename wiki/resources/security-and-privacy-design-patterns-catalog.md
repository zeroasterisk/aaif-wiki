---
type: resource
title: Security and Privacy Design Patterns Catalog
description: Open catalog defining reusable, implementation-independent architectural
  security and privacy design patterns for autonomous agent systems.
resource: https://github.com/aaif/wg-security-and-privacy/blob/9fdce8acf3b6640e31a08498bcfaa66f53c9c53b/meeting-notes/README.md
tags:
- catalog
- security
- patterns
- architecture
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:59:43.383695+00:00'
sources:
- id: evt-wg-security-and-privacy-file-d7a6875f36a3-8b0afa11
  resource: https://github.com/aaif/wg-security-and-privacy/blob/9fdce8acf3b6640e31a08498bcfaa66f53c9c53b/meeting-notes/README.md
  author: Alex Frazer
  last_modified: '2026-11-16T11:50:26-05:00'
- id: evt-wg-security-and-privacy-file-e3f78aaae09b-1f9fb425
  resource: https://github.com/aaif/wg-security-and-privacy/blob/9fdce8acf3b6640e31a08498bcfaa66f53c9c53b/meeting-notes/2026-10-13.md
  author: Alex Frazer
  last_modified: '2026-11-16T11:50:26-05:00'
---

# Overview

The Security and Privacy Design Patterns Catalog is an open repository deliverable maintained by the [Security and Privacy Working Group](../working-groups/security-and-privacy.md).[^evt-wg-security-and-privacy-file-d7a6875f36a3-8b0afa11] It curates reusable, implementation-independent architectural patterns designed to safeguard autonomous agent operations, manage execution authorities, and contain runtime compromises.[^evt-wg-security-and-privacy-file-e3f78aaae09b-1f9fb425]

# Architecture / Specification

The catalog standardizes core agentic security primitives into formal pattern specifications:

- **[Approval Checkpoint](../patterns/approval-checkpoint.md)**: Establishes synchronous policy gates and human oversight checkpoints prior to irreversible tool invocations.[^evt-wg-security-and-privacy-file-e3f78aaae09b-1f9fb425]
- **[Attested Isolated Runtime](../patterns/attested-isolated-runtime.md)**: Isolates sensitive decision loops and evidence signing within attested compute enclaves.[^evt-wg-security-and-privacy-file-e3f78aaae09b-1f9fb425]
- **[Kill Switch](../patterns/kill-switch.md)**: Provides out-of-band authority revocation and containment signaling across local runtimes and open-network verifiers.[^evt-wg-security-and-privacy-file-e3f78aaae09b-1f9fb425]

# Lifecycle History

Following catalog structure development initiated in July 2026, the first initial batch of baseline patterns—Approval Checkpoint, Attested Runtime Isolation, and Kill Switch—was merged to main in October 2026.[^evt-wg-security-and-privacy-file-d7a6875f36a3-8b0afa11][^evt-wg-security-and-privacy-file-e3f78aaae09b-1f9fb425]

[^evt-wg-security-and-privacy-file-d7a6875f36a3-8b0afa11]: https://github.com/aaif/wg-security-and-privacy/blob/9fdce8acf3b6640e31a08498bcfaa66f53c9c53b/meeting-notes/README.md
[^evt-wg-security-and-privacy-file-e3f78aaae09b-1f9fb425]: https://github.com/aaif/wg-security-and-privacy/blob/9fdce8acf3b6640e31a08498bcfaa66f53c9c53b/meeting-notes/2026-10-13.md
