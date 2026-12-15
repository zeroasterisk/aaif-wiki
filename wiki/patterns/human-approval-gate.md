---
type: pattern
title: Human Approval Gate
description: Workflow governance pattern requiring an authorized human decision on
  an exact immutable proposal before downstream tool execution, constrained by fatigue
  thresholds.
resource: https://github.com/aaif/wg-security-and-privacy/issues/35
tags:
- pattern
- governance
- human-in-the-loop
- authorization
- verification
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:34:00.946546+00:00'
sources:
- id: evt-wg-security-and-privacy-issue-35
  resource: https://github.com/aaif/wg-security-and-privacy/issues/35
  author: barka-bee
  last_modified: '2026-10-05T07:57:34+00:00'
---

# Overview
The Human Approval Gate pattern establishes an explicit workflow governance boundary requiring an authorized human decision on an exact, immutable proposal before downstream operations proceed. While intended to prevent unauthorized or destructive agent actions, empirical evaluations show that flat approval interfaces suffer from rapid reviewer fatigue, high rubber-stamping rates, and sharp drops in anomaly detection [^evt-wg-security-and-privacy-issue-35].

# Architecture / Specification

## Governance Flow
1. **Proposal Staging**: The agent prepares a candidate execution plan, including target parameters, intended effects, and cryptographic digests of the payload.
2. **Out-of-Band Presentation**: The proposal is routed to a designated human reviewer through an interface decoupled from the primary agent loop.
3. **Decision Binding**: The downstream execution harness executes the action only if accompanied by an explicit, cryptographically verifiable sign-off matching the proposal digest.

## Reviewer Fatigue and Failure Dynamics
Relying exclusively on manual human reviews introduces critical behavioral failure modes [^evt-wg-security-and-privacy-issue-35]:
- **Rubber-Stamping Behavior**: Field studies demonstrate that flat confirmation dialogs train reviewers to approve reflexively, with permission prompts reaching an overall approval rate of 97% [^evt-wg-security-and-privacy-issue-35].
- **Fatigue Decay**: In empirical testing, human reviewers detected dangerous commands in agent sessions only 13.6% of the time, degrading to approximately 5% after 50 prior prompts [^evt-wg-security-and-privacy-issue-35].
- **Automated Pre-Gating**: To maintain safety, gates must be paired with automated policy checks (such as static analysis or deterministic acceptance criteria) and review-velocity rate limiters before prompting human operators [^evt-wg-security-and-privacy-issue-35].

# Lifecycle History
Established as a foundational governance pattern. Refinements in issue #35 integrated empirical telemetry on reviewer fatigue decay to require automated pre-checks and velocity tracking alongside manual prompts.

# References
- [Agentic AI Security Best Practices](../guidelines/agentic-ai-security-best-practices.md)
- [Approval Checkpoint](../patterns/approval-checkpoint.md)
- [Proposal Execution Split](../patterns/proposal-execution-split.md)

[^evt-wg-security-and-privacy-issue-35]: https://github.com/aaif/wg-security-and-privacy/issues/35
