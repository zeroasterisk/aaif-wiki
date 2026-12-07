---
type: resource
title: Cross-Boundary Observability Model
description: Coordination framework structuring agent observability across LLM primitives,
  protocol boundaries, and an evidence-backed gap register.
resource: https://github.com/aaif/wg-observability-and-traceability/issues/81
tags:
- observability
- telemetry
- cross-boundary
- a2a
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:48:04.482675+00:00'
sources:
- id: evt-wg-observability-and-traceability-issue-81
  resource: https://github.com/aaif/wg-observability-and-traceability/issues/81
  author: 91pavan
  last_modified: '2026-12-06T17:21:52+00:00'
---

# Overview

The Cross-Boundary Observability Model is an analytical framework that structures observability requirements and telemetry propagation across heterogeneous agent protocol boundaries [^evt-wg-observability-and-traceability-issue-81]. It establishes boundary matrices and evidence-backed gap registers to evaluate agent-to-agent (A2A) interactions and callback tracking.

# Architecture / Specification

The model maintains an evidence-backed gap register evaluating operational boundaries [^evt-wg-observability-and-traceability-issue-81]:
- **Correlation vs. Explicit Causal Linkage**: Distinguishes superficial task ID correlation from explicit causal tracking when callers restart or redeliver terminal callbacks.
- **Evidence Evaluation**: Records what specifications currently define, what implementations demonstrate under test, and marks unverified behavior as explicitly not evaluated.
- **Action Tracking**: Identifies next operational actions, including reproduction runs, upstream implementation issues, and spec clarification requirements.

# Lifecycle History

Proposed under the Observability and Traceability Working Group (Issue #81) to transform static boundary matrices into testable, evidence-backed evaluation registers.

[^evt-wg-observability-and-traceability-issue-81]: https://github.com/aaif/wg-observability-and-traceability/issues/81
