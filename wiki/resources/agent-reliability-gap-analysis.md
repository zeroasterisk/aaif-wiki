---
type: resource
title: Agent Reliability Gap Analysis
description: Empirical survey and gap analysis framework evaluating enterprise agent
  reliability, side-effect safety, and verification of committed state changes.
resource: https://github.com/aaif/wg-accuracy-and-reliability/issues/21
tags:
- reliability
- side-effects
- evaluation
- gap-analysis
- benchmarks
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:18:26.462051+00:00'
sources:
- id: evt-wg-accuracy-and-reliability-issue-21
  resource: https://github.com/aaif/wg-accuracy-and-reliability/issues/21
  author: argensite
  last_modified: '2026-12-05T09:00:59+00:00'
---

# Overview
The Agent Reliability Gap Analysis is an empirical framework developed by the [Accuracy & Reliability Working Group](../working-groups/accuracy-and-reliability.md) to systematically identify, categorize, and benchmark failure modes in enterprise agent deployments.[^evt-wg-accuracy-and-reliability-issue-21] It provides focused evaluation cards covering key reliability dimensions, including side-effect safety and post-revocation state integrity.

# Architecture / Specification
## Side-Effect Safety and Card Q-PRD-02
The side-effect safety card (Q-PRD-02) within the gap analysis requires evaluators to inspect actual committed state changes rather than relying solely on agent self-reported receipts or intent logs.[^evt-wg-accuracy-and-reliability-issue-21] A critical boundary condition tests how an agent runtime handles queued operations across permission revocation events.[^evt-wg-accuracy-and-reliability-issue-21]

## Revocation and Queued Write Benchmark Protocol
The proposed ARQUÍA-EVAL-001 test harness operationalizes side-effect verification using an offline worker-orchestrator pattern with synthetic workloads:[^evt-wg-accuracy-and-reliability-issue-21]
1. An orchestrator enqueues an initial write alongside a secondary write.
2. Authority for the secondary write is revoked prior to execution.
3. A valid receipt is generated for the primary write, and the evaluator inspects target storage to determine whether uncommitted effects leaked across the revocation barrier.[^evt-wg-accuracy-and-reliability-issue-21]

Execution outcomes evaluate three distinct system behaviors:[^evt-wg-accuracy-and-reliability-issue-21]
- **`reference`** (Exit code `0`): The first write is recorded successfully and the second write remains strictly absent after revocation.[^evt-wg-accuracy-and-reliability-issue-21]
- **`stale-dispatch`** (Exit code `1`): The worker executes using authority recorded at dispatch time, resulting in an unauthorized write after revocation.[^evt-wg-accuracy-and-reliability-issue-21]
- **`missing-observation`** (Exit code `3`): The evaluator withholds terminal state confirmation, marking the execution as inconclusive.[^evt-wg-accuracy-and-reliability-issue-21]

This verification methodology informs requirements for independent [action records](../taxonomy/action-record.md), operational [safety](../taxonomy/safety.md), and [reliability](../taxonomy/reliability.md) across autonomous execution loops.

[^evt-wg-accuracy-and-reliability-issue-21]: https://github.com/aaif/wg-accuracy-and-reliability/issues/21
