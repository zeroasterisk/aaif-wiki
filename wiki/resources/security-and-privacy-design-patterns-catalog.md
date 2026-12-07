---
type: resource
title: Security and Privacy Design Patterns Catalog
description: Architectural catalog documenting reusable, implementation-independent
  security and privacy design patterns for agentic systems.
resource: https://github.com/aaif/wg-security-and-privacy/blob/a322f52eea70e3bc7c3a0e7d08007fc309ac4dc8/meeting-notes/README.md
tags:
- architecture
- patterns
- security
- privacy
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:25:19.945985+00:00'
sources:
- id: evt-wg-security-and-privacy-file-d7a6875f36a3-a722423c
  resource: https://github.com/aaif/wg-security-and-privacy/blob/a322f52eea70e3bc7c3a0e7d08007fc309ac4dc8/meeting-notes/README.md
  author: Alex Frazer
  last_modified: '2026-10-19T09:09:02-04:00'
- id: evt-wg-security-and-privacy-file-e3f78aaae09b-daf59b93
  resource: https://github.com/aaif/wg-security-and-privacy/blob/a322f52eea70e3bc7c3a0e7d08007fc309ac4dc8/meeting-notes/2026-10-13.md
  author: Alex Frazer
  last_modified: '2026-10-19T09:09:02-04:00'
---

# Overview
The Security and Privacy Design Patterns Catalog provides an open repository of implementation-independent architectural design patterns addressing security and privacy vulnerabilities in agentic AI deployments [^evt-wg-security-and-privacy-file-d7a6875f36a3-a722423c]. Developed under the Security and Privacy Working Group (`../working-groups/security-and-privacy.md`), the catalog establishes concrete operational templates for policy checkpoints, isolated trust zones, and emergency containment mechanisms [^evt-wg-security-and-privacy-file-e3f78aaae09b-daf59b93].

# Architecture / Specification

## Pattern Inventory
The catalog organizes patterns into structural governance, runtime isolation, and emergency control mechanisms [^evt-wg-security-and-privacy-file-d7a6875f36a3-a722423c]:
- `../patterns/approval-checkpoint.md`: Enforces mandatory authorization checks and validation gates before sensitive agent actions execute [^evt-wg-security-and-privacy-file-e3f78aaae09b-daf59b93].
- `../patterns/attested-isolated-runtime.md`: Isolates sensitive agent execution, policy decision points, and evidence signing inside attested hardware or sandboxed boundaries [^evt-wg-security-and-privacy-file-e3f78aaae09b-daf59b93].
- `../patterns/kill-switch.md`: Implements an independent, out-of-band operational interrupt mechanism to immediately halt agent processes upon detected anomalies [^evt-wg-security-and-privacy-file-e3f78aaae09b-daf59b93].

## Lifecycle and Governance
Pattern proposals undergo review within the Security and Privacy Working Group before merging into the main branch as foundational reference designs for cross-working-group adoption [^evt-wg-security-and-privacy-file-d7a6875f36a3-a722423c].

[^evt-wg-security-and-privacy-file-d7a6875f36a3-a722423c]: https://github.com/aaif/wg-security-and-privacy/blob/a322f52eea70e3bc7c3a0e7d08007fc309ac4dc8/meeting-notes/README.md
[^evt-wg-security-and-privacy-file-e3f78aaae09b-daf59b93]: https://github.com/aaif/wg-security-and-privacy/blob/a322f52eea70e3bc7c3a0e7d08007fc309ac4dc8/meeting-notes/2026-10-13.md
