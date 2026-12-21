---
type: resource
title: Accuracy and Reliability Survey Specification
description: Platform-neutral 16-question empirical survey capturing real-world AI
  deployment stages, operational failure modes, and industry standardization priorities.
resource: https://github.com/aaif/wg-accuracy-and-reliability/blob/36572aec9bd6c78db9b2ce27bf7f1b9b9d4834bd/deliverables/arwg-survey.md
tags:
- accuracy
- reliability
- survey
- methodology
- working-group-deliverable
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:56:56.321318+00:00'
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

The Accuracy and Reliability Survey is an empirical instrument developed by the [Accuracy & Reliability Working Group](../working-groups/accuracy-and-reliability.md) to gather firsthand operational data on artificial intelligence systems deployed in real-world environments[^evt-wg-accuracy-and-reliability-file-0e87c3ebe88a-a4aae891]. The survey standardizes 16 platform-neutral questions evaluating deployment maturity, direct practitioner responsibilities, human verification gates, operational constraints, failure manifestation, and shared industry priorities without tying data collection to a proprietary vendor platform[^evt-wg-accuracy-and-reliability-file-0e87c3ebe88a-a4aae891].

Survey responses are submitted anonymously to the Agentic AI Foundation for aggregate reporting and qualitative synthesis, helping prioritize foundational benchmarking frameworks, taxonomy terms, and reference architectures[^evt-wg-accuracy-and-reliability-file-0e87c3ebe88a-a4aae891].

# Architecture / Specification

The survey specification defines four reusable response formats: single-select, multi-select, single-response matrix (Likert scale), and inline text required upon conditional selection[^evt-wg-accuracy-and-reliability-file-0e87c3ebe88a-a4aae891].

### Questionnaire Structure

1. **Eligibility and Real-World Use (Q1):** Screens respondents based on focal-system maturity over the preceding six months. Stages include serious pilot, limited deployment, broad deployment, paused or retired systems, or early exit for non-production prototype and secondhand contexts[^evt-wg-accuracy-and-reliability-file-0e87c3ebe88a-a4aae891].
2. **System Profile (Q2–Q6):** Establishes the operational context by examining direct practitioner activities (design, evaluation, operation, approval), primary application domains, system structural topology, human checking protocols, and organization size[^evt-wg-accuracy-and-reliability-file-0e87c3ebe88a-a4aae891][^evt-wg-accuracy-and-reliability-pr-14].
3. **Benefits and Constraints (Q7–Q8):** Identifies primary organizational benefits contrasted against adoption bottlenecks and engineering constraints[^evt-wg-accuracy-and-reliability-file-0e87c3ebe88a-a4aae891][^evt-wg-accuracy-and-reliability-pr-14].
4. **Accuracy and Reliability Assessment (Q9–Q13):** Quantifies unacceptable result frequency, contributing failure factors, pre-impact failure recognition capability, worst-case consequences, and primary quality evidence sources[^evt-wg-accuracy-and-reliability-file-0e87c3ebe88a-a4aae891]. Key failure factors evaluate degradation following internal system modifications (model, prompt, or version updates) and unsafe state recovery following execution errors[^evt-wg-accuracy-and-reliability-pr-14].
5. **Future Priorities (Q14–Q16):** Evaluates preferred shared-industry standardization targets and technical resource formats[^evt-wg-accuracy-and-reliability-file-0e87c3ebe88a-a4aae891].

# Lifecycle History

- Deliverable document `deliverables/arwg-survey.md` established the initial 16-question platform-neutral specification[^evt-wg-accuracy-and-reliability-file-0e87c3ebe88a-a4aae891].
- PR #14 proposed structural question reordering, introduced specific Q10 factor evaluations for model/prompt regression and partial action cleanup failures, and added standardized anonymous data consent language[^evt-wg-accuracy-and-reliability-pr-14].

# References

- Deliverable Source: [`deliverables/arwg-survey.md`](https://github.com/aaif/wg-accuracy-and-reliability/blob/36572aec9bd6c78db9b2ce27bf7f1b9b9d4834bd/deliverables/arwg-survey.md)[^evt-wg-accuracy-and-reliability-file-0e87c3ebe88a-a4aae891]
- Revisions: [PR #14: fix(survey): add reliability rows, reorder questions, add consent](https://github.com/aaif/wg-accuracy-and-reliability/pull/14)[^evt-wg-accuracy-and-reliability-pr-14]

[^evt-wg-accuracy-and-reliability-file-0e87c3ebe88a-a4aae891]: https://github.com/aaif/wg-accuracy-and-reliability/blob/36572aec9bd6c78db9b2ce27bf7f1b9b9d4834bd/deliverables/arwg-survey.md
[^evt-wg-accuracy-and-reliability-pr-14]: https://github.com/aaif/wg-accuracy-and-reliability/pull/14
