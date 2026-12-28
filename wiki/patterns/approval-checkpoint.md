---
type: pattern
title: Approval Checkpoint
description: Runtime governance pattern binding human or policy approval records to
  exact execution payloads while enforcing single-step release and pre-execution withdrawal
  checks.
resource: https://github.com/aaif/wg-security-and-privacy/pull/63
tags:
- security
- governance
- runtime
- pattern
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:27:54.708946+00:00'
sources:
- id: evt-wg-security-and-privacy-pr-63
  resource: https://github.com/aaif/wg-security-and-privacy/pull/63
  author: suirindo
  last_modified: '2026-12-26T04:57:51+00:00'
- id: evt-wg-observability-and-traceability-pr-85
  resource: https://github.com/aaif/wg-observability-and-traceability/pull/85
  author: akshit9162
  last_modified: '2026-12-26T05:42:05+00:00'
---

# Overview
The Approval Checkpoint pattern binds an agent action proposal to an immutable verification and authorization record before downstream dispatch. It ensures that critical actions cannot proceed without an explicit approval token matched against the exact action parameters, while supporting cancellation and state withdrawal before release[^evt-wg-security-and-privacy-pr-63].

# Architecture / Specification
In an approval checkpoint, an agent execution engine pauses execution when an action crosses a high-impact policy boundary, such as a financial transaction or infrastructure modification. The checkpoint evaluates incoming approval records against the proposal payload[^evt-wg-security-and-privacy-pr-63].

## Atomic Release and Withdrawal Checks
Proposed enhancements to the pattern introduce a strict single-step release mechanism to prevent time-of-check to time-of-use (TOCTOU) race conditions between approval validation and tool release[^evt-wg-security-and-privacy-pr-63]:
- **Pre-Release Withdrawal**: If an authorized principal or policy engine issues a withdrawal prior to tool dispatch, the action is halted immediately and marked as cancelled.
- **Late Withdrawal**: A withdrawal received after execution release is rejected as too late for the immediate action, but it invalidates the approval token for any subsequent releases if the approval permitted multiple uses.
- **Single-Step Release**: Validation of the approval token's current revocation status and action dispatch must occur atomically in a single step to prevent execution of withdrawn authorizations.

## Telemetry and Observability During Approval Waits
When an agent is parked waiting for approval, tracing systems must surface the pending wait state before turn spans close. Experimental implementations emit intermediate OpenTelemetry log records immediately upon entering the wait state, preventing observability gaps during long-polling or asynchronous human evaluation[^evt-wg-observability-and-traceability-pr-85].

# Lifecycle History
The pattern was initially drafted within the Security and Privacy Working Group's design patterns catalog. PR #63 refined the pattern specification by formalizing atomic one-step release and withdrawal semantics against validation test cases[^evt-wg-security-and-privacy-pr-63]. Concurrently, the Observability and Traceability Working Group developed worked examples detailing telemetry emission for agents in waiting states[^evt-wg-observability-and-traceability-pr-85].

[^evt-wg-observability-and-traceability-pr-85]: https://github.com/aaif/wg-observability-and-traceability/pull/85
[^evt-wg-security-and-privacy-pr-63]: https://github.com/aaif/wg-security-and-privacy/pull/63
