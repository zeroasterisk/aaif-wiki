---
type: taxonomy
title: Excessive Agency
description: Security vulnerability where an agent is granted operational permissions
  and tool capabilities exceeding task requirements.
resource: https://github.com/aaif/ws-taxonomy-landscape/pull/111
tags:
- taxonomy
- security
- authorization
- governance
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:43:42.562082+00:00'
sources:
- id: evt-ws-taxonomy-landscape-pr-111
  resource: https://github.com/aaif/ws-taxonomy-landscape/pull/111
  author: nickfujita
  last_modified: '2026-12-01T08:36:30+00:00'
---

# Overview
Excessive agency is a security and governance vulnerability that occurs when an autonomous agent is provisioned with capabilities, tool access, or operational authority exceeding what is required to perform its designated task[^evt-ws-taxonomy-landscape-pr-111]. For example, assigning payment dispatch permissions to an agent tasked strictly with invoice summarization introduces an unneeded blast radius where hallucinations or prompt injections can result in unauthorized transactions[^evt-ws-taxonomy-landscape-pr-111].

# Architecture / Specification
Excessive agency is characterized by a mismatch between the declared purpose of an agent and its configured privilege floor:

- **Pre-Deployment Privilege Audit**: Security and governance reviews assess excessive agency prior to execution by comparing the agent's mandate and assigned task requirements against its granted tool APIs and permissions[^evt-ws-taxonomy-landscape-pr-111].
- **Independence from Autonomy Level**: Two agents operating at identical autonomy levels can possess radically divergent authority footprints; autonomy dictates operational oversight loops, whereas agency defines the breadth of executable side effects[^evt-ws-taxonomy-landscape-pr-111].
- **Distinction from Misuse**: Whereas agent mishandling or misuse describes operational actions executed by users or operators, excessive agency reflects latent architectural over-permissioning within the agent's harness and authorization configuration[^evt-ws-taxonomy-landscape-pr-111].

Enforcing least-privilege scoping, field masking, and explicit mandate limits prevents excessive agency across tool dispatch interfaces.

# Lifecycle History
- **November 2026**: Proposed in Taxonomy & Landscape PR #111 following Security & Privacy WG review as a distinct risk category evaluable before runtime deployment[^evt-ws-taxonomy-landscape-pr-111].

# References
- Mandate: [`../taxonomy/mandate.md`](../taxonomy/mandate.md)
- Guardrail: [`../taxonomy/guardrail.md`](../taxonomy/guardrail.md)
- Working group: [`../working-groups/security-and-privacy.md`](../working-groups/security-and-privacy.md)

[^evt-ws-taxonomy-landscape-pr-111]: https://github.com/aaif/ws-taxonomy-landscape/pull/111
