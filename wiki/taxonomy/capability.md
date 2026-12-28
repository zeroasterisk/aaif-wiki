---
type: taxonomy
title: Capability
description: Declared agent ability coupling access to external tools with explicit
  operational authority to execute within designated scopes.
resource: https://github.com/aaif/ws-taxonomy-landscape/pull/93
tags:
- taxonomy
- capability
- tools
- authority
- identity
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:03:20.015931+00:00'
sources:
- id: evt-ws-taxonomy-landscape-pr-93
  resource: https://github.com/aaif/ws-taxonomy-landscape/pull/93
  author: julianna-ciq
  last_modified: '2026-10-28T12:40:26+00:00'
---

# Overview

A capability represents a declared ability of an autonomous agent or subagent, coupling functional tool invocation with delegated operational authority to execute actions within designated policy constraints[^evt-ws-taxonomy-landscape-pr-93]. It establishes what an agent is permitted and equipped to accomplish within a given execution environment or discovery domain[^evt-ws-taxonomy-landscape-pr-93].

# Architecture / Specification

In agent discovery and identity workflows, capabilities serve as matching criteria between client requests and agent instances[^evt-ws-taxonomy-landscape-pr-93]:

- **Declaration:** Capabilities are declared within an agent's identity record or service manifest[^evt-ws-taxonomy-landscape-pr-93].
- **Discovery Matching:** Registries and routing gateways compare requested task capabilities against declared agent capabilities to resolve eligible handlers[^evt-ws-taxonomy-landscape-pr-93].
- **Structural Metadata:** Defined using SKOS-Lite vocabulary standards, while higher-level taxonomy categories and hierarchy links remain deferred during initial normalization[^evt-ws-taxonomy-landscape-pr-93].

Capabilities contrast with lower-level tools ([`tool.md`](tool.md)) and packaged instructions ([`skill.md`](skill.md)) by integrating authoritative policy permission with functional execution[^evt-ws-taxonomy-landscape-pr-93].

[^evt-ws-taxonomy-landscape-pr-93]: https://github.com/aaif/ws-taxonomy-landscape/pull/93
