---
type: taxonomy
title: Capability
description: A declared agent ability coupling access to external tools with explicit
  operational authority to execute.
resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-19.md
tags:
- taxonomy
- universal
- core
- identity
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:15:37.870199+00:00'
sources:
- id: evt-ws-taxonomy-landscape-file-53731cf2d2ba-9b1c5ae3
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-19.md
  author: Junjie Bu
  last_modified: '2026-12-01T10:57:10-08:00'
---

# Overview
A capability is a declared functional ability of an agent that couples access to a tool, interface, or model with the explicit authority required to execute it[^evt-ws-taxonomy-landscape-file-53731cf2d2ba-9b1c5ae3]. In the Agentic AI Foundation taxonomy, capability extends beyond passive software interfaces by incorporating runtime delegation and execution permissions essential for agent-to-agent discovery[^evt-ws-taxonomy-landscape-file-53731cf2d2ba-9b1c5ae3].

# Architecture / Specification
The term `capability` addresses specific agentic discovery and execution requirements:

- **Pairing Tool Access with Execution Authority**: A capability is not merely an endpoint definition; it binds operational availability (what the agent can call) with authorization (what the agent is permitted to perform on behalf of its principal)[^evt-ws-taxonomy-landscape-file-53731cf2d2ba-9b1c5ae3].
- **Resource and Agent Discovery**: Capabilities serve as the primary advertised unit during agent-to-agent (A2A) negotiation and decentralized resource discovery, allowing coordinator agents to select suitable subagents based on attested rights[^evt-ws-taxonomy-landscape-file-53731cf2d2ba-9b1c5ae3].
- **Contrast with Tool**: While a [tool](../taxonomy/tool.md) defines an external utility or API interface, a capability describes the agent's verified ability and entitlement to utilize that tool within an operational envelope[^evt-ws-taxonomy-landscape-file-53731cf2d2ba-9b1c5ae3].

# Lifecycle History
On 2026-10-19, the Taxonomy and Landscape workstream evaluated `capability` against standard English usage, voting to retain it as an approved universal term because of its distinctive role in agent discovery protocols combining tool access with delegated authority[^evt-ws-taxonomy-landscape-file-53731cf2d2ba-9b1c5ae3].

# References
- [Tool](../taxonomy/tool.md)
- [Principal](../taxonomy/principal.md)
- [Taxonomy and Landscape Workstream](../working-groups/taxonomy-and-landscape.md)

[^evt-ws-taxonomy-landscape-file-53731cf2d2ba-9b1c5ae3]: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-19.md
