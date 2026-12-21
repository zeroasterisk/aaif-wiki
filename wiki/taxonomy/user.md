---
type: taxonomy
title: User
description: An entity interacting with an agentic system, encompassing both human
  operators and autonomous AI agents.
resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-12.md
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
- id: evt-ws-taxonomy-landscape-file-52bb4d5679e5-c95843bf
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-12.md
  author: Junjie Bu
  last_modified: '2026-12-01T10:57:10-08:00'
- id: evt-ws-taxonomy-landscape-file-53731cf2d2ba-9b1c5ae3
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-19.md
  author: Junjie Bu
  last_modified: '2026-12-01T10:57:10-08:00'
---

# Overview
A user is an entity that interacts with, commands, or consumes services from an agentic system[^evt-ws-taxonomy-landscape-file-52bb4d5679e5-c95843bf]. Within the Agentic AI Foundation taxonomy, the term encompasses both human participants and autonomous software agents interacting through conversational interfaces, application programming interfaces, or protocol boundaries[^evt-ws-taxonomy-landscape-file-52bb4d5679e5-c95843bf].

# Architecture / Specification
The classification of users within agentic architectures establishes specific boundary constraints:

- **Inclusion of Non-Human Agents**: An autonomous agent acting as a client to another agent or service is categorized as a user within that session's boundary[^evt-ws-taxonomy-landscape-file-52bb4d5679e5-c95843bf].
- **Human Qualification Scope Note**: Because the unqualified term `user` includes both synthetic and natural entities, specification authors and system implementers must explicitly use the term "human user" whenever human physical presence, legal accountability, or direct oversight is strictly required[^evt-ws-taxonomy-landscape-file-52bb4d5679e5-c95843bf].
- **Distinction from Principal**: While a user is the direct conversational or operational counterparty interacting with a runtime interface, a [principal](../taxonomy/principal.md) is the entity bearing ultimate legal or operational accountability on whose behalf actions are executed[^evt-ws-taxonomy-landscape-file-53731cf2d2ba-9b1c5ae3].

# Lifecycle History
On 2026-10-12, the Taxonomy and Landscape workstream voted unanimously (4–0) to keep the term `user` with an expanded definition covering both humans and AI agents, pairing the definition with a scope note mandating the explicit qualifier "human user" where human participation is necessary[^evt-ws-taxonomy-landscape-file-52bb4d5679e5-c95843bf].

# References
- [Principal](../taxonomy/principal.md)
- [Identity](../taxonomy/identity.md)
- [Taxonomy and Landscape Workstream](../working-groups/taxonomy-and-landscape.md)

[^evt-ws-taxonomy-landscape-file-52bb4d5679e5-c95843bf]: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-12.md
[^evt-ws-taxonomy-landscape-file-53731cf2d2ba-9b1c5ae3]: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-19.md
