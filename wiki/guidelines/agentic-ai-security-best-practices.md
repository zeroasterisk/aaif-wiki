---
type: guideline
title: Agentic AI Security Best Practices
description: Implementation guidance and operational controls covering tool definition
  integrity, annotation drift, and runtime sandboxing.
resource: https://github.com/aaif/wg-security-and-privacy/pull/58
tags:
- security
- best-practices
- tool-integrity
- annotations
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:48:04.482675+00:00'
sources:
- id: evt-wg-security-and-privacy-pr-58
  resource: https://github.com/aaif/wg-security-and-privacy/pull/58
  author: stafordtituss
  last_modified: '2026-12-06T18:39:25+00:00'
---

# Overview

The Agentic AI Security Best Practices guide establishes implementation guidance and operational controls for managing security risks across agent tool execution, authorization surfaces, and runtime environments [^evt-wg-security-and-privacy-pr-58].

# Architecture / Specification

The guide outlines specific runtime and static verification controls [^evt-wg-security-and-privacy-pr-58]:
- **Comprehensive Definition Hashes**: Invariant hashes taken at session startup must cover tool descriptions, input schemas, and annotations (such as `readOnlyHint`). Partial hashing over description and schema alone fails to detect silent annotation flips.
- **Argument-Aware Classification**: Safety tiering must inspect runtime call arguments when tool write behavior depends on dynamic parameters (e.g., file-saving paths), preventing misclassification from manipulated hints.
- **Witnessed Logs and Post-Facto Verification**: Historical tool digests and witnessed logs enable reviewers to verify recorded tool digests against published reference labels.

# Lifecycle History

Augmented via PR #58 with Section 3.1 worked examples documenting tool annotation drift based on empirical HISTOR telemetry.

[^evt-wg-security-and-privacy-pr-58]: https://github.com/aaif/wg-security-and-privacy/pull/58
