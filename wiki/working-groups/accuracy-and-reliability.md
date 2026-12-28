---
type: working-group
title: Accuracy and Reliability Working Group
description: Technical working group standardizing evaluation methodologies, error
  classification cards, and grader reliability test suites.
resource: https://github.com/aaif/wg-accuracy-and-reliability/pull/27
tags:
- accuracy
- reliability
- evaluation
- working-group
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:29:20.586196+00:00'
sources:
- id: evt-wg-accuracy-and-reliability-pr-27
  resource: https://github.com/aaif/wg-accuracy-and-reliability/pull/27
  author: KomalSrinivasan
  last_modified: '2026-12-28T10:37:16+00:00'
---

# Overview
The Accuracy and Reliability Working Group establishes evaluation methodologies, error classification benchmarks, and reliability thresholds for agentic AI systems across production lifecycle stages[^evt-wg-accuracy-and-reliability-pr-27].

# Architecture / Specification
The working group compiles structured deliverable cards categorizing operational failure modes, calibration procedures, and testing frameworks:
- **Grader Reliability Card (Q-PRE-01)**: Provides guidance and audit criteria answering whether an LLM grader or judge is reliable enough to gate system releases[^evt-wg-accuracy-and-reliability-pr-27].
- **Verification Tests for Graders**:
  - Fault injection testing by planting known-wrong outcomes into runs previously passed by a grader to measure false acceptance rates[^evt-wg-accuracy-and-reliability-pr-27].
  - Multi-family re-grading by evaluating agent traces with an LLM from an alternate model family[^evt-wg-accuracy-and-reliability-pr-27].
  - Answer order swapping for pairwise graders to detect and measure position bias[^evt-wg-accuracy-and-reliability-pr-27].

# Lifecycle History
- **2026-12**: Contributed pre-release question card Q-PRE-01 defining audit criteria and calibration tests for automated LLM graders[^evt-wg-accuracy-and-reliability-pr-27].

[^evt-wg-accuracy-and-reliability-pr-27]: https://github.com/aaif/wg-accuracy-and-reliability/pull/27
