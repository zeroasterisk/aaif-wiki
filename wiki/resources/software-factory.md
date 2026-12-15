---
type: resource
title: Software Factory
description: Open-source, local-first control plane for running, verifying, and governing
  AI coding and operations agents via Rule-of-Two sandboxing, offline verification
  gates, and cryptographic approval binding.
resource: https://github.com/aaif/project-proposals/issues/82
tags:
- control-plane
- coding-agents
- verification
- sandboxing
- governance
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T08:08:44.162205+00:00'
sources:
- id: evt-project-proposals-issue-82
  resource: https://github.com/aaif/project-proposals/issues/82
  author: GoyalSidhant
  last_modified: '2026-12-14T16:23:53+00:00'
---

# Overview
Software Factory is an open-source, local-first control plane designed to execute, verify, and govern autonomous AI coding and operations agents across multi-repository environments and engineering teams.[^evt-project-proposals-issue-82] Proposed as an Agentic AI Foundation Sandbox project by Sidhant Goyal and the AgentRail engineering team, the platform establishes an architecture separating probabilistic agent generation from deterministic verification and human authorization.[^evt-project-proposals-issue-82]

# Architecture / Specification
Software Factory operates around an explicit sequential governance loop: agents propose, offline deterministic gates verify, humans approve exact commits or plans, isolated effectors apply changes, and an append-only event log and ledger record outcomes and spend.[^evt-project-proposals-issue-82]

Key architectural pillars include:[^evt-project-proposals-issue-82]
- **Rule-of-Two Credential & Sandbox Isolation**: Agent sandboxes run with zero host tokens, SSH keys, or upstream LLM credentials, enforcing deny-by-default network egress routed strictly through scoped model proxies, branch-restricted git proxies, and Model Context Protocol proxies using [agentgateway](../resources/agentgateway.md).[^evt-project-proposals-issue-82]
- **Independent Offline Verification (`--network=none`)**: Candidate commits are checked out in ephemeral offline verifier containers that evaluate gate policies defined in `.factory/` against the trusted base branch, running deterministic checks such as test suites, linters, typecheckers, diff limiters, path protections, and digest-pinned secret scanners.[^evt-project-proposals-issue-82]
- **Cryptographic Approval Binding**: Human approval checkpoints cryptographically bind to explicit plan hashes or commit SHAs, automatically invalidating prior approvals when new commits are pushed and enforcing separation-of-duties rules.[^evt-project-proposals-issue-82]
- **Declarative Factory-as-Code**: Workflows, Common Expression Language (CEL) risk evaluation rules, and gates are defined as declarative YAML validated against JSON Schema 2020-12 specifications.[^evt-project-proposals-issue-82]
- **Integration and Interoperability**: Implements client brokers and server endpoints for the Model Context Protocol, utilizes [AGENTS.md](../standards/agent-skills.md) and [SKILL.md](../standards/agent-skills.md) formats, and defines neutral adapter contracts for execution environments like [OpenSandbox](../resources/opensandbox.md) and runtimes like [goose](../resources/goose.md).[^evt-project-proposals-issue-82]

# References
- Architectural patterns: [Proposal-Execution Split](../patterns/proposal-execution-split.md), [Deterministic Acceptance Gate](../patterns/deterministic-acceptance-gate.md), [Approval Checkpoint](../patterns/approval-checkpoint.md)
- Infrastructure integrations: [agentgateway](../resources/agentgateway.md), [OpenSandbox](../resources/opensandbox.md), [goose](../resources/goose.md)

[^evt-project-proposals-issue-82]: https://github.com/aaif/project-proposals/issues/82
