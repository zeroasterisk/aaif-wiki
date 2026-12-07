---
type: working-group
title: Security and Privacy Working Group
description: AAIF technical working group establishing open threat models, architectural
  security patterns, best practices, and runtime control surfaces.
resource: https://github.com/aaif/wg-security-and-privacy/blob/753c03bf04b76f3966c5d723a6a29674a4b202c4/README.md
tags:
- security
- privacy
- working-group
- threat-modeling
- governance
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:42:37.283306+00:00'
sources:
- id: evt-wg-security-and-privacy-file-b33563055168-9fc74325
  resource: https://github.com/aaif/wg-security-and-privacy/blob/753c03bf04b76f3966c5d723a6a29674a4b202c4/README.md
  author: Alex Frazer
  last_modified: '2026-11-24T14:48:52-05:00'
- id: evt-wg-security-and-privacy-file-97645e09a3ef-beb23403
  resource: https://github.com/aaif/wg-security-and-privacy/blob/753c03bf04b76f3966c5d723a6a29674a4b202c4/reporting/2026-10-report.md
  author: Alex Frazer
  last_modified: '2026-11-24T14:45:03-05:00'
- id: evt-wg-security-and-privacy-file-d7a6875f36a3-6c9f8b96
  resource: https://github.com/aaif/wg-security-and-privacy/blob/753c03bf04b76f3966c5d723a6a29674a4b202c4/meeting-notes/README.md
  author: Alex Frazer
  last_modified: '2026-11-24T14:48:52-05:00'
- id: evt-wg-security-and-privacy-file-e0655f150c1d-ee787625
  resource: https://github.com/aaif/wg-security-and-privacy/blob/753c03bf04b76f3966c5d723a6a29674a4b202c4/meeting-notes/2026-11-24.md
  author: Alex Frazer
  last_modified: '2026-11-24T14:48:52-05:00'
---

# Overview

The Security and Privacy Working Group advances the Agentic AI Foundation's mission by establishing security and privacy as a shared discipline across the agentic AI ecosystem[^evt-wg-security-and-privacy-file-b33563055168-9fc74325]. The group produces open threat models, shared taxonomy terms, and reference design patterns that runtime developers, platform providers, and peer working groups can adopt to share operational responsibility for trustworthy agentic systems[^evt-wg-security-and-privacy-file-b33563055168-9fc74325].

Chaired by Alex Frazer (Runlayer) and co-chaired by Junjie Bu (Google), the group operates on an initial appointed leadership term running from March 1, 2026 through January 31, 2027[^evt-wg-security-and-privacy-file-b33563055168-9fc74325]. To accommodate international participation across North America, Europe, and the Asia-Pacific region, the working group conducts alternating biweekly sessions: a primary Tuesday meeting at 10:00 AM PT and an alternate-week APAC Monday session at 9:00 PM ET[^evt-wg-security-and-privacy-file-b33563055168-9fc74325].

# Architecture / Specification

The working group manages five primary workstream deliverables alongside emerging runtime standard proposals:

1. **Agentic AI Security Best Practices Guide**: Published as a community draft authored by Fernando Lucktemberg and Matthew Khouzam, providing implementation baselines covering credential handling, least privilege, and pipeline integrity[^evt-wg-security-and-privacy-file-97645e09a3ef-beb23403].
2. **Agentic AI Threat Modeling Gap Analysis and Framework Design**: Led by Alon Mazor and Fernando Lucktemberg, extending STRIDE and PASTA with MITRE ATLAS and OWASP ASI taxonomies to address autonomous agent execution risks[^evt-wg-security-and-privacy-file-97645e09a3ef-beb23403].
3. **Security and Privacy Design Patterns Catalog**: Led by Dan Kommatas and Sagar Dashora, curating formalized patterns including [approval checkpoints](../patterns/approval-checkpoint.md), [kill switches](../patterns/kill-switch.md), and [attested isolated runtimes](../patterns/attested-isolated-runtime.md)[^evt-wg-security-and-privacy-file-97645e09a3ef-beb23403].
4. **Cross-Working Group Security and Privacy Review Checklist**: Led by Govindaraj Palanisamy, establishing intake evaluation criteria across observability, commerce, and governance surfaces[^evt-wg-security-and-privacy-file-97645e09a3ef-beb23403].
5. **Taxonomy and Landscape Integration**: Coordinated with the horizontal taxonomy effort via delegates Katherine Druckman and Jautau White to ratify core definitions for security boundaries, tools, and actor authority[^evt-wg-security-and-privacy-file-97645e09a3ef-beb23403].
6. **Control Surfaces for Agentic Harnesses**: An emerging specification proposed via PR #45 standardizing Policy Decision Point (PDP) and Policy Enforcement Point (PEP) lifecycle hooks for agent runtimes[^evt-wg-security-and-privacy-file-d7a6875f36a3-6c9f8b96][^evt-wg-security-and-privacy-file-e0655f150c1d-ee787625].

# Lifecycle History

The working group held its initial orientation on February 17, 2026, and achieved formal charter approval in May 2026[^evt-wg-security-and-privacy-file-d7a6875f36a3-6c9f8b96]. In September 2026, the group met charter milestones for the Best Practices Guide and Design Patterns Catalog, moving them into public review and community PR intake in October 2026[^evt-wg-security-and-privacy-file-97645e09a3ef-beb23403]. In November 2026, discussion expanded to credential revocation mechanisms, supply chain defense, and cross-WG harmonization with the [agentic-routers-and-gateways](../working-groups/agentic-routers-and-gateways.md) and [attestation-and-evidence](../working-groups/attestation-and-evidence.md) workstreams[^evt-wg-security-and-privacy-file-d7a6875f36a3-6c9f8b96][^evt-wg-security-and-privacy-file-e0655f150c1d-ee787625].

# References

- Working Group Repository: https://github.com/aaif/wg-security-and-privacy
- Working Group Charter: `charter/charter.md`[^evt-wg-security-and-privacy-file-b33563055168-9fc74325]

[^evt-wg-security-and-privacy-file-97645e09a3ef-beb23403]: https://github.com/aaif/wg-security-and-privacy/blob/753c03bf04b76f3966c5d723a6a29674a4b202c4/reporting/2026-10-report.md
[^evt-wg-security-and-privacy-file-b33563055168-9fc74325]: https://github.com/aaif/wg-security-and-privacy/blob/753c03bf04b76f3966c5d723a6a29674a4b202c4/README.md
[^evt-wg-security-and-privacy-file-d7a6875f36a3-6c9f8b96]: https://github.com/aaif/wg-security-and-privacy/blob/753c03bf04b76f3966c5d723a6a29674a4b202c4/meeting-notes/README.md
[^evt-wg-security-and-privacy-file-e0655f150c1d-ee787625]: https://github.com/aaif/wg-security-and-privacy/blob/753c03bf04b76f3966c5d723a6a29674a4b202c4/meeting-notes/2026-11-24.md
