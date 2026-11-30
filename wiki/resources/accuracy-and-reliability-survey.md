---
type: resource
title: Accuracy & Reliability Working Group Survey
description: Platform-neutral 16-question empirical survey measuring real-world agentic
  failure modes, accuracy challenges, and operational reliability priorities.
resource: https://github.com/aaif/wg-accuracy-and-reliability/pull/9
tags:
- resource
- survey
- accuracy
- reliability
- benchmarks
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:07:34.671390+00:00'
sources:
- id: evt-wg-accuracy-and-reliability-pr-9
  resource: https://github.com/aaif/wg-accuracy-and-reliability/pull/9
  author: Sanjeev-S
  last_modified: '2026-09-28T06:27:12+00:00'
---

# Overview
The Accuracy & Reliability Working Group (ARWG) Survey is a platform-neutral empirical assessment instrument developed by the [Accuracy and Reliability Working Group](../working-groups/accuracy-and-reliability.md) to collect data on production agentic failure modes, accuracy constraints, and reliability engineering practices [^evt-wg-accuracy-and-reliability-pr-9]. The instrument gathers standardized feedback from practitioners across heterogeneous deployment topologies without favoring specific commercial frameworks [^evt-wg-accuracy-and-reliability-pr-9].

# Architecture / Specification
The survey defines sixteen structured questions organized into five sequential sections, complete with routing rules, screen-out paths, and field response validation [^evt-wg-accuracy-and-reliability-pr-9]:

- **Section 1: Eligibility (Q1):** Gating question verifying deployment context, equipped with three distinct screen-out paths routing ineligible respondents to a dedicated early-exit termination page [^evt-wg-accuracy-and-reliability-pr-9].
- **Section 2: About the System (Q2–Q5):** Gathers architectural topology, system scale, and execution characteristics; Q2 provides an extensible text write-in for alternate configurations, and Q5 is optional [^evt-wg-accuracy-and-reliability-pr-9].
- **Section 3: Benefits and Challenges (Q6–Q8):** Evaluates perceived operational advantages and engineering bottlenecks using five-choice response matrices incorporating explicit uncertainty options [^evt-wg-accuracy-and-reliability-pr-9].
- **Section 4: Accuracy and Reliability (Q9–Q13):** Investigates runtime hallucination rates, non-deterministic drift, verification gates, and failure containment across production tasks [^evt-wg-accuracy-and-reliability-pr-9].
- **Section 5: Future Priorities (Q14–Q16):** Identifies community tooling needs and roadmap priorities, concluding with an optional feedback field (Q16) and a formal post-submission acknowledgement [^evt-wg-accuracy-and-reliability-pr-9].

# Lifecycle History
- **2026:** Formally added as a platform-neutral survey specification in PR #9 with working Google Forms prototype mechanics and strict screen-out and answer-ordering controls [^evt-wg-accuracy-and-reliability-pr-9].

[^evt-wg-accuracy-and-reliability-pr-9]: https://github.com/aaif/wg-accuracy-and-reliability/pull/9
