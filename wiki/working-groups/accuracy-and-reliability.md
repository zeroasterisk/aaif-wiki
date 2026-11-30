---
type: working-group
title: Accuracy and Reliability Working Group
description: AAIF technical working group establishing evaluation standards, benchmark
  gap analyses, and engineering methodologies for agentic accuracy, reliability, and
  recovery.
resource: https://github.com/aaif/wg-accuracy-and-reliability/blob/5d92845ea3e56f680f5bb7522b9fcb2465326c43/D2-gap-analysis-benchmark-survey/README.md
tags:
- accuracy
- benchmarks
- evaluation
- governance
- reliability
- working-group
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:35:01.764727+00:00'
sources:
- id: evt-wg-accuracy-and-reliability-file-7aeb5dfddbe4-4f46b0d6
  resource: https://github.com/aaif/wg-accuracy-and-reliability/blob/5d92845ea3e56f680f5bb7522b9fcb2465326c43/D2-gap-analysis-benchmark-survey/README.md
  author: Jayanti Prajapati
  last_modified: '2026-11-14T19:01:28+05:30'
- id: evt-wg-accuracy-and-reliability-file-7c56f9dbb977-9627b543
  resource: https://github.com/aaif/wg-accuracy-and-reliability/blob/5d92845ea3e56f680f5bb7522b9fcb2465326c43/D2-gap-analysis-benchmark-survey/04-enterprise-use-case-patterns.md
  author: Jayanti Prajapati
  last_modified: '2026-11-14T19:01:28+05:30'
- id: evt-wg-accuracy-and-reliability-file-9eebb9802f5c-9ff82c8b
  resource: https://github.com/aaif/wg-accuracy-and-reliability/blob/5d92845ea3e56f680f5bb7522b9fcb2465326c43/D2-gap-analysis-benchmark-survey/02-purpose-and-audience.md
  author: Jayanti Prajapati
  last_modified: '2026-11-14T19:01:28+05:30'
- id: evt-wg-accuracy-and-reliability-file-a291f90c0e77-325f148d
  resource: https://github.com/aaif/wg-accuracy-and-reliability/blob/5d92845ea3e56f680f5bb7522b9fcb2465326c43/D2-gap-analysis-benchmark-survey/05-enterprise-requirements.md
  author: Jayanti Prajapati
  last_modified: '2026-11-14T19:01:28+05:30'
---

# Overview

The Accuracy and Reliability Working Group is an Agentic AI Foundation technical body developing empirical evaluation standards, benchmark gap analyses, and operational frameworks for enterprise agent systems[^evt-wg-accuracy-and-reliability-file-7aeb5dfddbe4-4f46b0d6]. The group focuses on defining clear requirements and remediation patterns for agentic failure modes, including non-deterministic tool failures, context drift, duplicate side effects, and diverging consumer-producer quality measures[^evt-wg-accuracy-and-reliability-file-7c56f9dbb977-9627b543].

# Architecture / Specification

## Deliverables and Workstreams

The working group structures its core initiatives across interdependent deliverables:
- **Deliverable D1 (Taxonomy and Terminology):** Foundational definitions and baseline terminology, standardizing terms such as [accuracy](../taxonomy/accuracy.md), [reliability](../taxonomy/reliability.md), and [recoverability](../taxonomy/recoverability.md) to feed into all subsequent working group outputs[^evt-wg-accuracy-and-reliability-file-7aeb5dfddbe4-4f46b0d6].
- **Deliverable D2 (Gap Analysis and Benchmark Survey):** Systematic review of established benchmarks, leaderboards, and evaluation tools mapped against enterprise use-case patterns and lifecycle requirements[^evt-wg-accuracy-and-reliability-file-7aeb5dfddbe4-4f46b0d6]. D2 focuses heavily on bridging consumer and producer perspectives on system quality[^evt-wg-accuracy-and-reliability-file-7c56f9dbb977-9627b543].
- **Deliverable D4 (Evaluation Framework and Guidance):** Prescriptive engineering guidance and testing methodologies derived directly from D2 findings to address identified industry gaps[^evt-wg-accuracy-and-reliability-file-7aeb5dfddbe4-4f46b0d6].

## Target Audience Personas and Question Cards

The working group aligns its deliverables against six distinct enterprise adopter personas[^evt-wg-accuracy-and-reliability-file-9eebb9802f5c-9ff82c8b]:
- **Builders:** Design-phase evaluation and component integration testing.
- **Evaluators / Data Scientists:** Selection of representative benchmarks matching target tasks.
- **Product Owners:** Proof of dependable task execution and acceptance criteria adherence.
- **Operators / SREs:** Runtime detection, verifiable telemetry, and deterministic recovery.
- **Governance / Risk Teams:** Auditability, compliance, and continuous assurance evidence.
- **Buyers / Adopters:** Validation of commercial vendor benchmark claims against production contexts.

To bridge abstract benchmark research with enterprise requirements, the group utilizes modular lifecycle "Question Cards" (e.g., Q-PRD-01 on durable execution and Q-PRD-02 on exactly-once side-effect safety) connecting specific patterns and requirements to open-source tools and standards[^evt-wg-accuracy-and-reliability-file-7aeb5dfddbe4-4f46b0d6].

# Lifecycle History

The working group initiated Deliverable D2 under the leadership of Brian Malone and Sanjeev Suresh, establishing an iterative drafting schedule aimed at initial completion by late 2026[^evt-wg-accuracy-and-reliability-file-7aeb5dfddbe4-4f46b0d6]. Contributions adhere to standard Linux Foundation Developer Certificate of Origin (DCO) sign-off rules and modular pull request reviews[^evt-wg-accuracy-and-reliability-file-7aeb5dfddbe4-4f46b0d6].

[^evt-wg-accuracy-and-reliability-file-7aeb5dfddbe4-4f46b0d6]: https://github.com/aaif/wg-accuracy-and-reliability/blob/5d92845ea3e56f680f5bb7522b9fcb2465326c43/D2-gap-analysis-benchmark-survey/README.md
[^evt-wg-accuracy-and-reliability-file-7c56f9dbb977-9627b543]: https://github.com/aaif/wg-accuracy-and-reliability/blob/5d92845ea3e56f680f5bb7522b9fcb2465326c43/D2-gap-analysis-benchmark-survey/04-enterprise-use-case-patterns.md
[^evt-wg-accuracy-and-reliability-file-9eebb9802f5c-9ff82c8b]: https://github.com/aaif/wg-accuracy-and-reliability/blob/5d92845ea3e56f680f5bb7522b9fcb2465326c43/D2-gap-analysis-benchmark-survey/02-purpose-and-audience.md
