---
type: resource
title: Accuracy and Reliability Survey
description: Platform-neutral 16-question empirical survey evaluating production agent
  deployment stages, failure modes, error recovery, and industry priorities.
resource: https://github.com/aaif/wg-accuracy-and-reliability/blob/36572aec9bd6c78db9b2ce27bf7f1b9b9d4834bd/deliverables/arwg-survey.md
tags:
- accuracy
- reliability
- survey
- evaluation
- working-group
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:24:19.980709+00:00'
sources:
- id: evt-wg-accuracy-and-reliability-file-0e87c3ebe88a-a4aae891
  resource: https://github.com/aaif/wg-accuracy-and-reliability/blob/36572aec9bd6c78db9b2ce27bf7f1b9b9d4834bd/deliverables/arwg-survey.md
  author: Jessie Zhang
  last_modified: '2026-10-15T14:09:14-07:00'
- id: evt-wg-accuracy-and-reliability-pr-14
  resource: https://github.com/aaif/wg-accuracy-and-reliability/pull/14
  author: Jessie1989
  last_modified: '2026-10-15T21:09:55+00:00'
---

# Overview
The AAIF Accuracy and Reliability Survey is a platform-neutral 16-question empirical assessment instrument developed by the [Accuracy and Reliability Working Group](../working-groups/accuracy-and-reliability.md) to collect data on operational challenges, failure rates, and governance practices across production AI agent deployments[^evt-wg-accuracy-and-reliability-file-0e87c3ebe88a-a4aae891]. The instrument evaluates real-world system behavior over an active six-month practitioner observation window[^evt-wg-accuracy-and-reliability-file-0e87c3ebe88a-a4aae891].

To ensure vendor neutrality and encourage transparent reporting, survey responses are collected without identifying personal or organizational data, storing responses for aggregated synthesis by the working group under Linux Foundation governance[^evt-wg-accuracy-and-reliability-file-0e87c3ebe88a-a4aae891][^evt-wg-accuracy-and-reliability-pr-14].

# Architecture / Specification
## Response Formats
The survey specifies four platform-neutral input formats[^evt-wg-accuracy-and-reliability-file-0e87c3ebe88a-a4aae891]:
- **Single select**: Exactly one mutually exclusive option.
- **Multi-select**: One or more non-exclusive options.
- **Single-response matrix**: One Likert-scale rating per evaluation row.
- **Inline text**: Short text entry conditionally required when an "Other" or "Something else" option is checked.

## Section Hierarchy and Question Structure
1. **Eligibility and Deployment Screening (Q1)**: Filters respondents based on hands-on deployment experience[^evt-wg-accuracy-and-reliability-file-0e87c3ebe88a-a4aae891]. Participants working on serious pilots, limited deployments, broad deployments, or recently paused/retired systems continue through the survey; those with only demo, secondhand, or non-work research experience are routed to an early-exit completion point[^evt-wg-accuracy-and-reliability-file-0e87c3ebe88a-a4aae891].
2. **System Baseline (Q2–Q6)**: Establishes context for a single focal system, covering direct practitioner tasks (Q2), functional work domain (Q3), system orchestration structure (Q4), human oversight and checking mechanisms (Q5), and organizational headcount scale (Q6)[^evt-wg-accuracy-and-reliability-file-0e87c3ebe88a-a4aae891][^evt-wg-accuracy-and-reliability-pr-14].
3. **Benefits and Challenges (Q7–Q8)**: Captures the primary realized business or technical benefits (Q7) alongside operational constraints and blockers (Q8)[^evt-wg-accuracy-and-reliability-file-0e87c3ebe88a-a4aae891][^evt-wg-accuracy-and-reliability-pr-14].
4. **Accuracy and Reliability Failure Modes (Q9–Q13)**: Evaluates unacceptable failure frequency (Q9), specific failure causes (Q10), detection latency prior to real-world impact (Q11), consequence severity (Q12), and primary verification evidence utilized (Q13)[^evt-wg-accuracy-and-reliability-file-0e87c3ebe88a-a4aae891]. Evaluated factors include post-update regression (model or prompt version drift) and uncontained error recovery failures (such as dangling partial writes)[^evt-wg-accuracy-and-reliability-pr-14].
5. **Industry Priorities (Q14–Q16)**: Identifies shared cross-industry tooling and standard priorities (Q14), preferred working group deliverable formats (Q15), and open qualitative commentary (Q16)[^evt-wg-accuracy-and-reliability-file-0e87c3ebe88a-a4aae891].

# References
- [Accuracy and Reliability Working Group](../working-groups/accuracy-and-reliability.md)
- [Accuracy](../taxonomy/accuracy.md)
- [Reliability](../taxonomy/reliability.md)
- [Agent Reliability Gap Analysis](../resources/agent-reliability-gap-analysis.md)

[^evt-wg-accuracy-and-reliability-file-0e87c3ebe88a-a4aae891]: https://github.com/aaif/wg-accuracy-and-reliability/blob/36572aec9bd6c78db9b2ce27bf7f1b9b9d4834bd/deliverables/arwg-survey.md
[^evt-wg-accuracy-and-reliability-pr-14]: https://github.com/aaif/wg-accuracy-and-reliability/pull/14
