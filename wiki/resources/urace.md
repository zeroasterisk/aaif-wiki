---
type: resource
title: URACE Specification
description: Blueprint-driven specification and orchestration loop providing 72 modular
  patterns, rule-graph tracking, and cognitive compaction for autonomous agents.
resource: https://github.com/aaif/project-proposals/issues/60
tags:
- resource
- specification
- runtime
- orchestration
- mcp
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:22:37.542945+00:00'
sources:
- id: evt-project-proposals-issue-60
  resource: https://github.com/aaif/project-proposals/issues/60
  author: joaoalbertocsjunior
  last_modified: '2026-10-16T00:44:11+00:00'
---

# Overview

The Universal Recursive Autonomous Co-Founder Engine (URACE) is a blueprint-first specification designed to standardize portable, runtime-agnostic agent orchestration loops [^evt-project-proposals-issue-60]. Proposed for entry into the AAIF Sandbox stage, URACE departs from heavy, packaged software frameworks by supplying an install-as-bootstrap architectural specification (`URACE.md`) composed of 72 reusable building blocks, patterns, contracts, and mechanisms dedicated to the public domain under CC0 1.0 [^evt-project-proposals-issue-60].

# Architecture / Specification

## Structural Blueprint Architecture

URACE models autonomous agents through composable, zero-dependency architectural primitives that can be selectively imported and adapted into Python, TypeScript, or other codebases [^evt-project-proposals-issue-60]:
- **Dynamic Counterpart to AGENTS.md:** Whereas static repository files define baseline instructions for code assistants, URACE acts as an active runtime loop that interprets goals, tracks evolutionary state, and enforces boundaries [^evt-project-proposals-issue-60].
- **Pluggable Executors via MCP & Goose:** Decouples lifecycle governance from execution mechanics by treating [Model Context Protocol](../governance/technical-committee.md) clients/servers and tools such as [goose](../resources/goose.md) as pluggable code executors while URACE manages rule enforcement and state verification [^evt-project-proposals-issue-60].
- **Token-Preserving Lifecycle Compaction:** Defines an execution compression protocol (`urace /compact`) that periodically aggregates linear execution logs into a structured semantic Cognitive Resume, mitigating context window degradation over long-running recursive sessions [^evt-project-proposals-issue-60].
- **Deterministic Rule-Graph Tracking:** Changes are bound to a queryable rule graph snapshot (`urace /rules`), maintaining explicit provenance back to human permissions [^evt-project-proposals-issue-60].

# Lifecycle History

- **October 2026**: Formal project proposal submitted to the AAIF Technical Committee for admission into the Sandbox stage [^evt-project-proposals-issue-60].

# References

- Goose Agent Engine: [goose.md](goose.md)
- Project Proposals Process: [project-proposal-process.md](../policies/project-proposal-process.md)

[^evt-project-proposals-issue-60]: https://github.com/aaif/project-proposals/issues/60
