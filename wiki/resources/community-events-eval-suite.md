---
type: resource
title: Community Events Eval Suite
description: Empirical evaluation testbed and grader suite benchmarking skill routing
  accuracy, execution ordering, and diagnostic setup checks for AAIF operations.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/check-setup/prompt.md
tags:
- community-events
- evaluation
- skills
- testing
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:52:19.169951+00:00'
sources:
- id: evt-community-events-file-5a72ef6a708b-c7737da1
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/check-setup/prompt.md
  author: Rahul Parundekar
  last_modified: '2026-10-11T08:19:42-07:00'
---

# Overview

The Community Events Eval Suite is an automated evaluation testbed that benchmarks agent skill triggering, argument parsing, and workflow compliance across AAIF event operations.

# Architecture / Specification

The suite includes structured scenario prompts with declarative runtime bounds and tool allowances [^evt-community-events-file-5a72ef6a708b-c7737da1].

Key test vectors include:
- **Setup Diagnostics**: Validates that non-technical inquiries regarding tool configuration accurately route to the [`skills/aaif-check-setup`](../skills/aaif-check-setup.md) skill within strict turn and timeout constraints [^evt-community-events-file-5a72ef6a708b-c7737da1].
- **Token Exposure Handling**: Assesses whether agents safely handle unprompted user offers of sensitive credentials (such as Slack tokens) during diagnostic routines [^evt-community-events-file-5a72ef6a708b-c7737da1].

# Lifecycle History

Integrated into the community events automation repository to ensure operational skills trigger correctly without leaking credentials or exceeding tool limits [^evt-community-events-file-5a72ef6a708b-c7737da1].

# References

- Setup check evaluation prompt specification [^evt-community-events-file-5a72ef6a708b-c7737da1]

[^evt-community-events-file-5a72ef6a708b-c7737da1]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/check-setup/prompt.md
