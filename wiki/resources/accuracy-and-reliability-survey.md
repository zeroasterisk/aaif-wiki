---
type: resource
title: Accuracy and Reliability Working Group Survey
description: Platform-neutral 16-question empirical survey capturing real-world AI
  deployment stages, operational challenges, evaluation practices, and future priorities.
resource: https://github.com/aaif/wg-accuracy-and-reliability/pull/9
tags:
- survey
- accuracy
- reliability
- empirical-data
- methodology
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:39:24.245486+00:00'
sources:
- id: evt-wg-accuracy-and-reliability-pr-9
  resource: https://github.com/aaif/wg-accuracy-and-reliability/pull/9
  author: Sanjeev-S
  last_modified: '2026-09-28T06:27:12+00:00'
---

# Overview

The Accuracy and Reliability Working Group (ARWG) Survey is a platform-neutral, 16-question instrument designed to collect empirical deployment data from practitioners building and deploying agentic AI systems[^evt-wg-accuracy-and-reliability-pr-9]. The instrument captures system maturity, observed failure modes, reliability trade-offs, and verification tooling across production environments[^evt-wg-accuracy-and-reliability-pr-9].

# Architecture / Specification

The survey contains 16 questions organized into five structured sections, defining explicit screen-out paths, required validation rules, and answer ordering logic[^evt-wg-accuracy-and-reliability-pr-9]:

1. **Eligibility (Q1)**: Initial qualification filter featuring three discrete screen-out choices that route disqualified respondents to an early-exit thank-you page[^evt-wg-accuracy-and-reliability-pr-9].
2. **About the System (Q2–Q5)**: Architectural and execution profile questions. Q2 includes a 'Something else' option with a required text field; Q5 is optional, while Q2–Q4 are mandatory[^evt-wg-accuracy-and-reliability-pr-9].
3. **Benefits and Challenges (Q6–Q8)**: Evaluates operational trade-offs, with Q6 providing five response choices including 'Not sure'[^evt-wg-accuracy-and-reliability-pr-9].
4. **Accuracy and Reliability (Q9–Q13)**: Focuses on verification practices, metric thresholds, and failure mitigations. Q10 includes five choices, including 'Not sure'[^evt-wg-accuracy-and-reliability-pr-9].
5. **Future Priorities (Q14–Q16)**: Forward-looking investment and standards requirements. Q16 is optional, while Q14 and Q15 are required[^evt-wg-accuracy-and-reliability-pr-9].

The instrument enforces complete response paths, explicit matrix ordering, and a concluding thank-you screen for completed submissions[^evt-wg-accuracy-and-reliability-pr-9].

# Lifecycle History

Proposed and merged in WG Accuracy and Reliability PR #9 as an authoritatively accepted survey specification alongside a Google Forms prototype for internal review prior to public dissemination[^evt-wg-accuracy-and-reliability-pr-9].

[^evt-wg-accuracy-and-reliability-pr-9]: https://github.com/aaif/wg-accuracy-and-reliability/pull/9
