---
type: taxonomy
title: Reversibility
description: Taxonomy property measuring the feasibility, technical mechanism, and
  operational cost required to restore prior state after an agent effect occurs.
resource: https://github.com/aaif/ws-taxonomy-landscape/pull/41
tags:
- taxonomy
- safety
- governance
- reversibility
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:46:35.566350+00:00'
sources:
- id: evt-ws-taxonomy-landscape-pr-41
  resource: https://github.com/aaif/ws-taxonomy-landscape/pull/41
  author: julianna-ciq
  last_modified: '2026-10-02T03:38:32+00:00'
---

# Overview

Reversibility is a taxonomy property defining the capacity, operational complexity, and resource cost required to restore a system to its previous state following an agent-executed action or protected effect [^evt-ws-taxonomy-landscape-pr-41]. It provides a foundational dimension for risk evaluation and governance design when setting operational boundaries for autonomous workflows.

# Architecture / Specification

Reversibility informs gate selection and oversight models across agentic reference architectures [^evt-ws-taxonomy-landscape-pr-41]. When an action exhibits high reversal costs or irreversible side effects (such as external financial transfers, permanent data deletion, or outbound public communications), architectural controls must enforce upstream approval mechanisms like the [Human approval gate](../patterns/human-approval-gate.md) or strict deterministic gates prior to effect execution.

[^evt-ws-taxonomy-landscape-pr-41]: https://github.com/aaif/ws-taxonomy-landscape/pull/41
