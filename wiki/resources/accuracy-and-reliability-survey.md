---
type: resource
title: Accuracy and Reliability Working Group Survey
description: Platform-neutral 16-question empirical survey instrument evaluating production
  agent deployment stages, failure modes, accuracy, and reliability priorities.
resource: https://github.com/aaif/wg-accuracy-and-reliability/pull/9
tags:
- survey
- accuracy
- reliability
- benchmarks
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:26:22.796174+00:00'
sources:
- id: evt-wg-accuracy-and-reliability-pr-9
  resource: https://github.com/aaif/wg-accuracy-and-reliability/pull/9
  author: Sanjeev-S
  last_modified: '2026-09-28T06:27:12+00:00'
---

# Overview
The Accuracy and Reliability Working Group (ARWG) Survey is a platform-neutral, 16-question empirical instrument designed to gather industry data on agent architectures, operational failure modes, and verification practices across production deployments.[^evt-wg-accuracy-and-reliability-pr-9]

# Architecture / Specification
The survey is organized into five structured sections governing qualification, system profiles, operational friction, evaluation criteria, and future research priorities:[^evt-wg-accuracy-and-reliability-pr-9]

- **Eligibility (Q1)**: Initial screening question with three dedicated screen-out exit routes leading to an early exit page for unqualified respondents.
- **About the System (Q2–Q5)**: Baseline architectural data, system classification with inline write-in options (e.g., "Something else" in Q2), and deployment characteristics (Q5 is optional).
- **Benefits and Challenges (Q6–Q8)**: Practitioner assessments of operational value and technical hurdles, including five-point Likert scales with explicit "Not sure" choices in Q6.
- **Accuracy and Reliability (Q9–Q13)**: Measurement frameworks, verification hurdles, and empirical error rates in production runs, including five response choices with "Not sure" in Q10.
- **Future Priorities (Q14–Q16)**: Standards, benchmark requirements, and forward-looking research needs (Q16 is optional).

# Lifecycle History
Authored within [Accuracy & Reliability Working Group](../working-groups/accuracy-and-reliability.md), the instrument was submitted and merged via PR #9 with a working Google Forms prototype for review prior to general public field distribution.[^evt-wg-accuracy-and-reliability-pr-9]

[^evt-wg-accuracy-and-reliability-pr-9]: https://github.com/aaif/wg-accuracy-and-reliability/pull/9
