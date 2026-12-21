---
type: pattern
title: Proposal-Execution Split
description: Architectural governance pattern separating probabilistic agent intent,
  authorization decisions, and execution into distinct operational boundaries.
resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/66
tags:
- pattern
- governance
- security
- workflows
- invariants
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:17:25.084434+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-pr-66
  resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/66
  author: smcd
  last_modified: '2026-12-03T05:28:06+00:00'
---

# Overview

The proposal-execution split is an architectural governance pattern that isolates the probabilistic generation of proposed actions from deterministic policy authorization and execution dispatch. Agents operate within a proposal-only boundary, emitting structured intents that cannot directly invoke side-effecting operations without traversing an independent policy decision engine.

# Architecture / Specification

The pattern establishes three distinct decoupled layers: the proposer (agent generating non-deterministic candidate actions), the gatekeeper (deterministic policy engine or approval authority), and the executor (isolated subsystem possessing credentials to enact side effects). Under proposed identity additions, whenever an automated policy evaluates a proposal, the evaluated inputs must explicitly include the parties on whose behalf the run acts—specifically the principal and the directing entity[^evt-wg-workflows-and-process-integration-pr-66]. If any required party identifier is missing or unverified, the decision fails closed and must never default to an allow state[^evt-wg-workflows-and-process-integration-pr-66].

# Lifecycle History

Initially formulated by the Workflows and Process Integration Working Group as a foundational agentic safety pattern, the specification was extended in PR #66 to formalize mandatory authority inputs and prevent implicit authorization under missing principal identities[^evt-wg-workflows-and-process-integration-pr-66].

[^evt-wg-workflows-and-process-integration-pr-66]: https://github.com/aaif/wg-workflows-and-process-integration/pull/66
