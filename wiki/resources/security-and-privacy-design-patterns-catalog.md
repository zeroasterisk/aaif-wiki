---
type: resource
title: Security and Privacy Design Patterns Catalog
description: Implementation-independent catalog of reusable architectural design patterns
  addressing security, containment, and verification in agentic systems.
resource: https://github.com/aaif/wg-security-and-privacy/blob/a322f52eea70e3bc7c3a0e7d08007fc309ac4dc8/meeting-notes/2026-10-13.md
tags:
- security
- patterns
- architecture
- catalog
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:58:22.136400+00:00'
sources:
- id: evt-wg-security-and-privacy-file-e3f78aaae09b-daf59b93
  resource: https://github.com/aaif/wg-security-and-privacy/blob/a322f52eea70e3bc7c3a0e7d08007fc309ac4dc8/meeting-notes/2026-10-13.md
  author: Alex Frazer
  last_modified: '2026-10-19T09:09:02-04:00'
- id: evt-wg-security-and-privacy-file-d7a6875f36a3-a722423c
  resource: https://github.com/aaif/wg-security-and-privacy/blob/a322f52eea70e3bc7c3a0e7d08007fc309ac4dc8/meeting-notes/README.md
  author: Alex Frazer
  last_modified: '2026-10-19T09:09:02-04:00'
---

# Overview
The Security and Privacy Design Patterns Catalog is an open repository of implementation-agnostic architectural patterns maintained by the [Security and Privacy Working Group](../working-groups/security-and-privacy.md) [^evt-wg-security-and-privacy-file-d7a6875f36a3-a722423c]. It equips software architects and agent harness developers with structural blueprints to prevent unauthorized action dispatch, isolate untrusted tools, and guarantee containment during failure modes [^evt-wg-security-and-privacy-file-e3f78aaae09b-daf59b93].

# Architecture / Specification
The catalog standardizes recurring architectural mechanisms across agent boundaries [^evt-wg-security-and-privacy-file-e3f78aaae09b-daf59b93]:
- [approval-checkpoint](../patterns/approval-checkpoint.md): Binds human or policy approval tokens directly to immutable execution payloads prior to runtime invocation [^evt-wg-security-and-privacy-file-e3f78aaae09b-daf59b93].
- [attested-isolated-runtime](../patterns/attested-isolated-runtime.md): Enforces policy mediation and cryptographic proof signing within confidential computing environments and hardware roots of trust [^evt-wg-security-and-privacy-file-e3f78aaae09b-daf59b93].
- [kill-switch](../patterns/kill-switch.md): Establishes out-of-band monitoring and execution severance hooks to terminate autonomous agent processes upon boundary violations [^evt-wg-security-and-privacy-file-e3f78aaae09b-daf59b93].

# Lifecycle History
The design patterns catalog was organized into a formal deliverable structure in July 2026 [^evt-wg-security-and-privacy-file-d7a6875f36a3-a722423c]. In October 2026, initial drafts of the approval checkpoint, attested runtime isolation, and kill switch patterns merged into the main branch, establishing the baseline foundation for upcoming pattern iterations [^evt-wg-security-and-privacy-file-e3f78aaae09b-daf59b93].

# References
- Security and Privacy Working Group Meeting Minutes (2026-10-13): `meeting-notes/2026-10-13.md` [^evt-wg-security-and-privacy-file-e3f78aaae09b-daf59b93]

[^evt-wg-security-and-privacy-file-d7a6875f36a3-a722423c]: https://github.com/aaif/wg-security-and-privacy/blob/a322f52eea70e3bc7c3a0e7d08007fc309ac4dc8/meeting-notes/README.md
[^evt-wg-security-and-privacy-file-e3f78aaae09b-daf59b93]: https://github.com/aaif/wg-security-and-privacy/blob/a322f52eea70e3bc7c3a0e7d08007fc309ac4dc8/meeting-notes/2026-10-13.md
