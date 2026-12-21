---
type: working-group
title: Identity and Trust Working Group
description: Technical working group developing vendor-neutral standards, attestation
  models, and delegation semantics for authenticating and governing AI agents.
resource: https://github.com/aaif/wg-identity-and-trust/blob/03635504ad1c4ab99631967b15705bf947f64f1e/reporting/2026-08-report.md
tags:
- working-group
- identity
- trust
- delegation
- governance
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:02:51.631027+00:00'
sources:
- id: evt-wg-identity-and-trust-file-922f59c26329-928a222f
  resource: https://github.com/aaif/wg-identity-and-trust/blob/03635504ad1c4ab99631967b15705bf947f64f1e/reporting/2026-08-report.md
  author: Dedeoglu
  last_modified: '2026-11-01T20:45:38+01:00'
- id: evt-wg-identity-and-trust-issue-22
  resource: https://github.com/aaif/wg-identity-and-trust/issues/22
  author: MarcMolas
  last_modified: '2026-10-31T22:24:55+00:00'
---

# Overview

The Identity and Trust Working Group (WG Identity & Trust) is an AAIF technical body responsible for defining open standards, attestation models, and architectural specifications governing agent identity, delegated authority, and trust relationships.[^evt-wg-identity-and-trust-file-922f59c26329-928a222f] The working group is chaired by Grant Miller (IBM) and Alper Dedeoğlu (SAP SE).[^evt-wg-identity-and-trust-file-922f59c26329-928a222f]

# Architecture / Specification

### Sub-Working Groups

The working group organizes its deliverables across three primary sub-working groups:[^evt-wg-identity-and-trust-file-922f59c26329-928a222f]

- **Taxonomy:** Establishes foundational definitions for trust, attestation, delegation, and identifiers, aligning terminology with the broader [Taxonomy and Landscape Working Group](../working-groups/taxonomy-and-landscape.md).[^evt-wg-identity-and-trust-file-922f59c26329-928a222f]
- **Reference Architecture:** Formulates modular primitives and system interaction models governing agent identity attestation, verifiable delegation chains, cascade revocation, and accountability isolation.[^evt-wg-identity-and-trust-file-922f59c26329-928a222f] It also develops conformance appendices evaluating designs against standard delegation invariants.[^evt-wg-identity-and-trust-issue-22]
- **Critical Use Cases:** Maps identity lifecycle stages (naming, deployment, delegation, access control, audit, and retirement) across Internal, B2B, and B2C interaction models, detailing requirements for dynamic per-request authorization and selective disclosure.[^evt-wg-identity-and-trust-file-922f59c26329-928a222f]

### External Alignment

To ensure enterprise applicability, the working group systematically evaluates external production designs and reference frameworks, including NVIDIA's Secure Agent Workspace architecture and Uber's agentic identity systems.[^evt-wg-identity-and-trust-file-922f59c26329-928a222f]

# References

- [Delegated-Authority Conformance Cases](../resources/delegated-authority-conformance-cases.md)
- [Agent Identity Primitives](../standards/agent-identity-primitives.md)
- [Identity](../taxonomy/identity.md)

[^evt-wg-identity-and-trust-file-922f59c26329-928a222f]: https://github.com/aaif/wg-identity-and-trust/blob/03635504ad1c4ab99631967b15705bf947f64f1e/reporting/2026-08-report.md
[^evt-wg-identity-and-trust-issue-22]: https://github.com/aaif/wg-identity-and-trust/issues/22
