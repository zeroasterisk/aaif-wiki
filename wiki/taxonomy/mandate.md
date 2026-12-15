---
type: taxonomy
title: Mandate
description: Explicit authorization granting an agent bounded authority to act on
  behalf of a principal within declared operational and legal constraints.
resource: https://github.com/aaif/wg-identity-and-trust/issues/10
tags:
- taxonomy
- identity
- governance
- authorization
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:23:27.938762+00:00'
sources:
- id: evt-wg-identity-and-trust-issue-10
  resource: https://github.com/aaif/wg-identity-and-trust/issues/10
  author: smcd
  last_modified: '2026-09-23T23:55:33+00:00'
---

# Overview

A mandate is an explicit authorization granting an AI agent bounded authority to act on behalf of a principal, formalizing operational boundaries, permissions, and duration [^evt-wg-identity-and-trust-issue-10]. Within agentic systems, mandates govern delegation chains and programmatic tool invocation while distinguishing technical capabilities from underlying legal authority.

# Architecture / Specification

### Disambiguation: Engineering vs. Legal Meaning
In engineering specifications such as protocol-level task delegators, a mandate is frequently modeled as a signed authorization token or capability descriptor [^evt-wg-identity-and-trust-issue-10]. However, technical implementations must account for distinct legal interpretations across jurisdictions [^evt-wg-identity-and-trust-issue-10]:

- **Civil-law systems**: A mandate constitutes a formal contract of agency establishing legal representation and fiduciary liability [^evt-wg-identity-and-trust-issue-10].
- **European Digital Identity (EUDI) framework**: A mandate is represented as an electronic attestation of attributes for powers of representation rather than an arbitrary runtime payload [^evt-wg-identity-and-trust-issue-10].
- **Protocol assertions**: Technical agent frameworks must avoid conflating protocol-level delegation objects with statutory agency contracts, ensuring cross-organizational hops document the legal record holder [^evt-wg-identity-and-trust-issue-10].

### Delegation Boundaries and Legal Roles
When mandates cross organizational boundaries, each hop entails legal governance duties such as data processing relationships under GDPR Article 28 or controller-to-controller disclosures [^evt-wg-identity-and-trust-issue-10]. Mandates in high-risk agentic contexts must maintain clarity regarding whether the principal, provider, or deployer holds custody over the resulting action logs [^evt-wg-identity-and-trust-issue-10].

# Lifecycle History
Under [Identity and Trust](../working-groups/identity-and-trust.md) issue #10, the definition of mandate was reviewed to prevent confusion between technical authorization tokens and formal civil-law agency contracts [^evt-wg-identity-and-trust-issue-10].

[^evt-wg-identity-and-trust-issue-10]: https://github.com/aaif/wg-identity-and-trust/issues/10
