---
type: guideline
title: Agentic AI Security Best Practices
description: Operational security guidelines and verification controls covering tool
  definition integrity, annotations, credential isolation, and workstation agent containment.
resource: https://github.com/aaif/wg-security-and-privacy/pull/60
tags:
- security
- best-practices
- credentials
- sandboxing
- workstation
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:22:43.408732+00:00'
sources:
- id: evt-wg-security-and-privacy-pr-60
  resource: https://github.com/aaif/wg-security-and-privacy/pull/60
  author: duolaAmengweb3
  last_modified: '2026-12-20T04:30:54+00:00'
---

# Overview

The Agentic AI Security Best Practices Guide defines operational security principles, attack surface classifications, and verification controls for hosting and integrating autonomous agents across enterprise and developer environments.

# Architecture / Specification

The guideline specifies core defenses across architectural risk zones:
- **Tool Definition Integrity & Annotations**: Mitigating tool poisoning and schema drift via cryptographic binding and static verification.
- **Origin-Scoped Local Credential Proxying**: Isolating workstation and developer agent processes from raw secrets by routing tool and API calls through a local credential proxy that binds credentials to strictly authorized origins, minimizing agent process blast radius [^evt-wg-security-and-privacy-pr-60].
- **Execution Containment**: Restricting agent access to sensitive hosts, environment variables, and persistent storage layers.

# Lifecycle History

- **2026-12**: Workstation-specific credential proxy guidelines and blast-radius evaluation rows introduced in PR #60 for Section 2 Pattern 3 [^evt-wg-security-and-privacy-pr-60].

[^evt-wg-security-and-privacy-pr-60]: https://github.com/aaif/wg-security-and-privacy/pull/60
