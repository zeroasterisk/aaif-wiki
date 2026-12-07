---
type: taxonomy
title: Witness Scope
description: Taxonomy classification designating the custody category and observation
  vantage point of an entity attesting an agent execution record.
resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-05.md
tags:
- taxonomy
- observability
- attestation
- evidence
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:45:45.622050+00:00'
sources:
- id: evt-ws-taxonomy-landscape-file-ef681ca7158b-01adc16a
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-05.md
  author: Junjie Bu
  last_modified: '2026-12-01T10:57:10-08:00'
---

# Overview

Witness scope defines the custody category and structural vantage point of an observer attesting to an agent's execution records or runtime behavior [^evt-ws-taxonomy-landscape-file-ef681ca7158b-01adc16a]. It categorizes the independence and authority of the telemetry source, establishing whether observation data is captured by internal harness instrumentation, an intermediary proxy, or a detached external witness.

# Specification

During taxonomy triage, the Taxonomy and Landscape Workstream retained witness scope as an essential Observability and Traceability concept while folding the former entry for self-reported telemetry directly into its scope notes [^evt-ws-taxonomy-landscape-file-ef681ca7158b-01adc16a]. Under this classification:

- **Self-Reported Scope**: Telemetry emitted directly by an agent runtime or model harness without independent boundary verification [^evt-ws-taxonomy-landscape-file-ef681ca7158b-01adc16a].
- **Intermediary Scope**: Telemetry captured by transport proxies, gateways, or policy enforcement points situated along communication paths.
- **Independent Witness Scope**: Telemetry and cryptographic receipts produced by isolated runtimes, operating system kernels, or hardware roots of trust.

# Lifecycle History

Evaluated and formally retained in the master taxonomy on 2026-10-05 [^evt-ws-taxonomy-landscape-file-ef681ca7158b-01adc16a]. The related term `self-reported` was culled as redundant with plain English and merged into the descriptive scope criteria of witness scope [^evt-ws-taxonomy-landscape-file-ef681ca7158b-01adc16a].

# References

- [ws-taxonomy-landscape Meeting Notes (2026-10-05)](https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-05.md)

[^evt-ws-taxonomy-landscape-file-ef681ca7158b-01adc16a]: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-05.md
