---
type: taxonomy
title: Agent-on-Agent Manipulation
description: Universal security taxonomy term defining the deliberate or unintended
  influence, manipulation, or subversion of one agent by another agent during inter-agent
  interactions.
resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-11-23.md
tags:
- taxonomy
- security
- threat-modeling
- multi-agent
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:45:45.622050+00:00'
sources:
- id: evt-ws-taxonomy-landscape-file-ef915dca0e43-10e94c95
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-11-23.md
  author: Junjie Bu
  last_modified: '2026-12-01T10:57:10-08:00'
---

# Overview

Agent-on-agent manipulation is a security classification describing scenarios where one AI agent influences, tricks, or subverts another agent during inter-agent communication, delegation, or tool execution [^evt-ws-taxonomy-landscape-file-ef915dca0e43-10e94c95]. It captures adversarial or unintended behavioral divergence introduced between autonomous agents across boundary protocols.

# Specification

The concept was established during taxonomy triage to distinguish multi-agent threats from single-agent vulnerabilities and direct human exploitation [^evt-ws-taxonomy-landscape-file-ef915dca0e43-10e94c95]:

- **Distinction from Derailment**: Whereas single-agent derailment represents internal drift or unintended failure without external malicious intervention, agent-on-agent manipulation requires inter-agent interaction [^evt-ws-taxonomy-landscape-file-ef915dca0e43-10e94c95].
- **Distinction from Misuse**: Distinguishes inter-agent subversion from direct human operator misuse, mishandling, or sabotage [^evt-ws-taxonomy-landscape-file-ef915dca0e43-10e94c95].
- **Alignment with Threat Models**: Corresponds to multi-agent communication security risks such as OWASP Agentic Top 10 ASI07 (Insecure Inter-Agent Communication and Agent-to-Agent Spoofing) [^evt-ws-taxonomy-landscape-file-ef915dca0e43-10e94c95].

# Lifecycle History

Originally submitted under the title `multi-agent misdirection` [^evt-ws-taxonomy-landscape-file-53731cf2d2ba-9b1c5ae3]. On 2026-11-23, the Taxonomy and Landscape Workstream voted 5 to 1 to retain the concept, adopting the prefix `agent-on-agent` and replacing `misdirection` with `manipulation` to ensure comprehensive coverage across both hostile attacks and emergent manipulation [^evt-ws-taxonomy-landscape-file-ef915dca0e43-10e94c95].

# References

- [ws-taxonomy-landscape Meeting Notes (2026-11-23)](https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-11-23.md)

[^evt-ws-taxonomy-landscape-file-ef915dca0e43-10e94c95]: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-11-23.md
