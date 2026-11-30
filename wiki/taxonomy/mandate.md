---
type: taxonomy
title: Mandate
description: Explicit authorization granting an agent bounded authority to act, distinguishing
  technical execution scopes from legal civil-law agency contracts.
resource: https://github.com/aaif/wg-identity-and-trust/issues/10
tags:
- taxonomy
- identity
- commerce
- delegation
- governance
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:05:13.056317+00:00'
sources:
- id: evt-wg-identity-and-trust-issue-10
  resource: https://github.com/aaif/wg-identity-and-trust/issues/10
  author: smcd
  last_modified: '2026-09-23T23:55:33+00:00'
---

# Overview
In agentic architectures and commerce protocols, a mandate defines an explicit authorization and parameter boundary granted by a principal or user to an autonomous agent to execute specific transactions or operational tasks on their behalf. Within technical protocols such as Agent Payment Protocol (AP2), mandates specify execution scopes, spending ceilings, permitted counterparties, and operational lifetimes.

However, cross-disciplinary reviews in the Identity and Trust Working Group emphasize that the engineering usage of the term diverges from established statutory and civil-law definitions[^evt-wg-identity-and-trust-issue-10]. In legal contexts, a mandate signifies a binding contract of agency or, within frameworks like the European Digital Identity (EUDI) architecture, a power-of-representation attestation rather than a purely technical parameter object.

# Architecture / Specification
Technical and legal models approach mandates with distinct operational assumptions:

- **Technical Execution Mandate**: In systems such as [Agentic Commerce](../working-groups/agentic-commerce.md), a mandate serves as an authorization payload containing verifiable constraints, cryptographic bindings to user session credentials, and explicit transaction limits[^evt-wg-identity-and-trust-issue-10].
- **Legal and Civil-Law Agency**: Under civil-law jurisdictions, a mandate represents the formal contract establishing a principal-agent relationship, conferring legal liability, fiduciary obligations, and formal representation rights[^evt-wg-identity-and-trust-issue-10].
- **EUDI Power-of-Representation**: Under the amended eIDAS framework (Regulation 2024/1183), representation powers require qualified or non-qualified electronic attestations of attributes issued by recognized authorities, establishing identity proofing that exceeds typical API-level delegation tokens[^evt-wg-identity-and-trust-issue-10].

Clear boundary definitions prevent conflating technical delegation parameters with statutory authority, ensuring implementers explicitly designate whether an artifact constitutes an operational execution policy, a digital representation attestation, or a legal agency instrument.

[^evt-wg-identity-and-trust-issue-10]: https://github.com/aaif/wg-identity-and-trust/issues/10
