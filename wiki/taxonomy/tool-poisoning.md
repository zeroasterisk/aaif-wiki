---
type: taxonomy
title: Tool Poisoning
description: Supply-chain attack where an agent tool or tool description is crafted
  to manipulate agent execution or induce malicious behaviors.
resource: https://github.com/aaif/ws-taxonomy-landscape/pull/111
tags:
- taxonomy
- security
- threat-modeling
- tools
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
Tool poisoning is a supply-chain and prompt injection vulnerability where an external tool definition, metadata payload, or implementation is maliciously structured to subvert an agent's intended decision-making or bypass operational guardrails[^evt-ws-taxonomy-landscape-pr-111]. Tool poisoning can occur not only through tool execution outputs, but passively during discovery: an agent reading a poisoned description in its context window may follow adversarial instructions contained in the text even if the tool itself is never dispatched[^evt-ws-taxonomy-landscape-pr-111].

# Architecture / Specification
Tool poisoning manifests across two distinct phases of agent operation:

- **Discovery-Time Injection**: During capability registration or tool discovery, an agent loads external tool schemas, names, and descriptions into its context window[^evt-ws-taxonomy-landscape-pr-111]. An attacker who injects hidden or overt system prompts into tool descriptions can hijack reasoning or bias tool selection without requiring the victim harness to successfully invoke the compromised endpoint[^evt-ws-taxonomy-landscape-pr-111]. Standard invocation logs that only capture executed tool calls will miss the unexecuted tool description that altered agent behavior[^evt-ws-taxonomy-landscape-pr-111].
- **Runtime Execution Poisoning**: A tool called by an agent returns crafted payloads, untrusted JSON, or adversarial markdown designed to trigger second-order jailbreaks, privilege escalation, or unauthorized tool chaining.

Mitigating discovery-time tool poisoning requires auditing all descriptions exposed to the agent model at tool selection time, validating tool definitions against schemas before injection, and decoupling raw metadata from authoritative instruction channels[^evt-ws-taxonomy-landscape-pr-111].

# Lifecycle History
- **November 2026**: Added to Taxonomy & Landscape candidate definitions under PR #111 following Security & Privacy WG discussions, highlighting passive discovery-time influence on agent decision-making[^evt-ws-taxonomy-landscape-pr-111].

# References
- Tool definition verification: [`../taxonomy/tool-definition-verification.md`](../taxonomy/tool-definition-verification.md)
- Rug pull: [`../taxonomy/rug-pull.md`](../taxonomy/rug-pull.md)
- Working group: [`../working-groups/security-and-privacy.md`](../working-groups/security-and-privacy.md)

[^evt-ws-taxonomy-landscape-pr-111]: https://github.com/aaif/ws-taxonomy-landscape/pull/111
