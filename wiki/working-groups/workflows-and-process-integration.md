---
type: working-group
title: Workflows and Process Integration Working Group
description: AAIF technical working group establishing reference architectures, workflow
  patterns, and empirical integration baselines for agentic automation.
resource: https://github.com/aaif/wg-workflows-and-process-integration/issues/65
tags:
- working-group
- workflows
- governance
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:37:36.291074+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-issue-65
  resource: https://github.com/aaif/wg-workflows-and-process-integration/issues/65
  author: itafra
  last_modified: '2026-11-19T15:48:31+00:00'
- id: evt-wg-workflows-and-process-integration-pr-64
  resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/64
  author: yaron2
  last_modified: '2026-11-23T04:29:24+00:00'
---

# Overview
The Workflows and Process Integration Working Group defines reusable patterns, integration standards, and reference architectures governing autonomous and human-in-the-loop agentic workflows.

# Architecture / Specification
The working group designs workflow primitives, boundary controls, and coordination patterns connecting agents to humans, tools, and enterprise processes. Key areas of focus include approval checkpoints, bounded convergence loops, and human-in-the-loop review boundaries.

# Lifecycle History
In October 2026, the working group filed its monthly operational report [^evt-wg-workflows-and-process-integration-pr-64] and initiated an exploratory track on reference architectures for agent-led product development and continuous improvement [^evt-wg-workflows-and-process-integration-issue-65]. This exploration addresses an ongoing multi-agent product lifecycle across six iterative stages:
1. Understand the problem by gathering customer evidence and defining outcomes.
2. Develop an approach evaluating feasibility, user experience, commercial, and legal dimensions.
3. Build and validate solutions with automated tests and customer feedback.
4. Deliver and support adoption.
5. Measure performance against target outcomes.
6. Improve and revise solutions or redirect focus based on operational findings.

The proposed reference architecture explores a personal assistant role orchestrating domain-specialist agents across organizational boundaries, escalating questions to product managers whenever decisions exceed an agent's mandate [^evt-wg-workflows-and-process-integration-issue-65].

# References
- [Workflows and Process Integration Repository](https://github.com/aaif/wg-workflows-and-process-integration)

[^evt-wg-workflows-and-process-integration-issue-65]: https://github.com/aaif/wg-workflows-and-process-integration/issues/65
[^evt-wg-workflows-and-process-integration-pr-64]: https://github.com/aaif/wg-workflows-and-process-integration/pull/64
