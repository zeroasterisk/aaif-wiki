---
type: guideline
title: Auditable Harness Evaluation Principles
description: Framework defining eight observable properties required to publish reproducible,
  falsifiable agent harness evaluation claims.
resource: https://github.com/aaif/wg-observability-and-traceability/issues/66
tags:
- harness
- evaluation
- observability
- benchmarking
- auditing
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:59:25.808240+00:00'
sources:
- id: evt-wg-observability-and-traceability-issue-66
  resource: https://github.com/aaif/wg-observability-and-traceability/issues/66
  author: narko4u
  last_modified: '2026-10-20T21:24:20+00:00'
---

# Overview
Auditable harness evaluation establishes the minimum criteria an evaluation of an agentic execution harness must publish to allow independent parties to re-run and falsify claims[^evt-wg-observability-and-traceability-issue-66]. As competitive differentiation moves from standalone foundation models to the [execution harness](../taxonomy/harness.md), claims of system conformance or accuracy become untestable without verifiable public transcripts, independent grading, and committed benchmarks[^evt-wg-observability-and-traceability-issue-66].

Under active scoping within the [Observability & Traceability Working Group](../working-groups/observability-and-traceability.md), this framework defines eight observable properties that audit-grade evaluation claims must exhibit[^evt-wg-observability-and-traceability-issue-66].

# Architecture / Specification
Rather than imposing rigid scoring models or wire formats, the framework specifies eight auditable properties for evaluation claims[^evt-wg-observability-and-traceability-issue-66]:

1. **Commitment Before Observation**: The test case set must be cryptographically hashed and published before execution results are known, preventing post-hoc corpus tuning[^evt-wg-observability-and-traceability-issue-66].
2. **Coverage Identity**: Published execution transcripts must cover exactly the committed test suite; missing cases cannot be counted as passes, and duplicate runs cannot inflate scores[^evt-wg-observability-and-traceability-issue-66].
3. **Pinned Trust Root**: Transcript verification keys must be published out-of-band to prevent circular, self-authenticated claims[^evt-wg-observability-and-traceability-issue-66].
4. **Separation of Observation and Judgement**: The harness records operational system behavior, whereas an external evaluation tool assesses alignment against expected outcomes; harnesses cannot grade their own telemetry[^evt-wg-observability-and-traceability-issue-66].
5. **Typed Outcomes and First-Class Refusals**: Transcripts must record `attempted`, `observed`, `accepted`, and `effects_verified` as distinct states, explicitly classifying failure causes—such as model refusals, policy denials, infrastructure failures, or skipped jobs[^evt-wg-observability-and-traceability-issue-66].
6. **Benign Cost Tracking**: Evaluations must state what legitimate actions must not be blocked and record measured operational overhead or false-positive denials, rather than assuming unmeasured costs are zero[^evt-wg-observability-and-traceability-issue-66].
7. **Adversarial Maintenance**: The test corpus must be actively probed and patched over time, replaying historic regression suites upon any repair[^evt-wg-observability-and-traceability-issue-66].
8. **Temporal Bounds and Withdrawal**: For authorization evaluations, the record must capture exact chronological sequencing (`T(approval) < T(action)`), validity bounds, and post-withdrawal behavior within specified time windows[^evt-wg-observability-and-traceability-issue-66].

# Lifecycle History
These properties were proposed in October 2026 within the AAIF Observability & Traceability Working Group (Issue #66) as a cross-cutting use case linking the trace model and conformance test kits[^evt-wg-observability-and-traceability-issue-66].

# References
- [^evt-wg-observability-and-traceability-issue-66]: AAIF WG Observability & Traceability, Issue #66: *Harness evaluation: define what an evaluation claim must publish*.

[^evt-wg-observability-and-traceability-issue-66]: https://github.com/aaif/wg-observability-and-traceability/issues/66
