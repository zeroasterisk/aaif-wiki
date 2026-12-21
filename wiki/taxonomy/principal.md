---
type: taxonomy
title: Principal
description: A human or collection of humans represented in a system or action on
  whose behalf an agent operates and who bears accountability.
resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-19.md
tags:
- taxonomy
- universal
- governance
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
- id: evt-ws-taxonomy-landscape-file-046f0824f830-2264b94e
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-11-16.md
  author: Junjie Bu
  last_modified: '2026-12-01T10:57:10-08:00'
---

# Overview
A principal is a human or collection of humans represented in an agentic system or action, on whose authority and behalf an agent operates, and who ultimately bears legal, financial, or operational accountability[^evt-ws-taxonomy-landscape-file-53731cf2d2ba-9b1c5ae3]. In the Agentic AI Foundation governance framework, every autonomous agent action must resolve to at least one identifiable principal[^evt-ws-taxonomy-landscape-file-53731cf2d2ba-9b1c5ae3].

# Architecture / Specification
The principal concept serves as the foundational anchor for delegated authority and auditability:

- **Human Accountability Requirement**: Unlike a [user](../taxonomy/user.md), which may be an artificial agent, a principal is strictly defined as a natural person or collection of natural persons (such as an organization or legal entity)[^evt-ws-taxonomy-landscape-file-53731cf2d2ba-9b1c5ae3].
- **Action Attribution Invariant**: Every operational action taken by an agent must maintain an unbroken chain of attribution leading to at least one principal[^evt-ws-taxonomy-landscape-file-53731cf2d2ba-9b1c5ae3]. Proactive, scheduled, or orphaned agent actions do not operate without a principal; accountability defaults to the deploying or administrative entity[^evt-ws-taxonomy-landscape-file-53731cf2d2ba-9b1c5ae3].
- **Scope of Representation**: The principal may confer specific execution authority via a [mandate](../taxonomy/mandate.md) or identity credentials, restricting the agent's delegation boundaries[^evt-ws-taxonomy-landscape-file-53731cf2d2ba-9b1c5ae3].

# Lifecycle History
On 2026-10-19, the Taxonomy and Landscape workstream evaluated the definition of `principal`, rejecting non-human abstractions to establish that a principal must be a human or collection of humans and asserting that every agent action must possess at least one principal[^evt-ws-taxonomy-landscape-file-53731cf2d2ba-9b1c5ae3]. On 2026-11-16, PR #94 spurred ongoing legal and technical boundary debates regarding enterprise attribution and multi-tenancy[^evt-ws-taxonomy-landscape-file-046f0824f830-2264b94e].

# References
- [User](../taxonomy/user.md)
- [Mandate](../taxonomy/mandate.md)
- [Identity](../taxonomy/identity.md)
- [Taxonomy and Landscape Workstream](../working-groups/taxonomy-and-landscape.md)

[^evt-ws-taxonomy-landscape-file-046f0824f830-2264b94e]: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-11-16.md
[^evt-ws-taxonomy-landscape-file-53731cf2d2ba-9b1c5ae3]: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-19.md
