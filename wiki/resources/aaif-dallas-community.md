---
type: resource
title: AAIF Dallas Community Web Architecture
description: Static summit web architecture, React frontend, and AWS S3/CloudFront
  deployment pipeline powering the AAIF Dallas Agentic AI Summit.
resource: https://github.com/aaif/aaif-dallas-community/pull/2
tags:
- community
- events
- infrastructure
- aaif-dallas
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:11:34.183419+00:00'
sources:
- id: evt-aaif-dallas-community-pr-2
  resource: https://github.com/aaif/aaif-dallas-community/pull/2
  author: npgovintarajan
  last_modified: '2026-11-23T04:53:35+00:00'
- id: evt-aaif-dallas-community-file-725780e0f599-e0afb449
  resource: https://github.com/aaif/aaif-dallas-community/blob/9ee767202ead7d87455fcc04e6638836501625f3/.github/workflows/content-change.yml
  author: Govindaraj Palanisamy
  last_modified: '2026-11-23T00:02:12-06:00'
- id: evt-aaif-dallas-community-file-b4bb79555894-8bac897f
  resource: https://github.com/aaif/aaif-dallas-community/blob/9ee767202ead7d87455fcc04e6638836501625f3/infrastructure/static-site.yml
  author: Govindaraj Palanisamy
  last_modified: '2026-11-23T00:02:12-06:00'
- id: evt-aaif-dallas-community-file-28802fbf11c8-a0805ead
  resource: https://github.com/aaif/aaif-dallas-community/blob/9ee767202ead7d87455fcc04e6638836501625f3/.github/workflows/deploy.yml
  author: Govindaraj Palanisamy
  last_modified: '2026-11-23T01:10:11-06:00'
- id: evt-aaif-dallas-community-file-2ac4893aa049-e1fe43a4
  resource: https://github.com/aaif/aaif-dallas-community/blob/9ee767202ead7d87455fcc04e6638836501625f3/docs/content-management.md
  author: Govindaraj Palanisamy
  last_modified: '2026-11-23T01:10:11-06:00'
- id: evt-aaif-dallas-community-file-509a7fef8a34-033bfcc9
  resource: https://github.com/aaif/aaif-dallas-community/blob/9ee767202ead7d87455fcc04e6638836501625f3/public/images/core-team/README.md
  author: Govindaraj Palanisamy
  last_modified: '2026-11-23T01:10:11-06:00'
---

# Overview
The AAIF Dallas Community Web Architecture defines the static web delivery platform and automation pipeline for the Agentic AI Summit hosted by the AAIF Dallas chapter [^evt-aaif-dallas-community-pr-2]. Built as a JSON-driven React application, the architecture serves community, event, and sponsor pages, integrates Luma registration, and deploys as a static site hosted on Amazon S3 and distributed via Amazon CloudFront [^evt-aaif-dallas-community-pr-2].

# Architecture / Specification
The architecture decouples content management, static rendering, and deployment automation:

- **Frontend Experience**: A JSON-driven React single-page application rendering summit schedules, community team directories, sponsor listings, and external Luma registration workflows [^evt-aaif-dallas-community-pr-2].
- **Infrastructure Configuration**: Cloud infrastructure managed through CloudFormation templates (`infrastructure/static-site.yml`) configuring S3 static website hosting buckets, CloudFront distributions, and TLS certificate bindings [^evt-aaif-dallas-community-file-b4bb79555894-8bac897f].
- **Continuous Integration and Deployment**: Automated GitHub Actions workflows orchestrate content validation (`.github/workflows/content-change.yml`), accessibility testing, and production artifact deployment (`.github/workflows/deploy.yml`) to AWS environments [^evt-aaif-dallas-community-pr-2][^evt-aaif-dallas-community-file-725780e0f599-e0afb449][^evt-aaif-dallas-community-file-28802fbf11c8-a0805ead].
- **Content Management**: Standardized operational workflows for event managers and community organizers managing content schema files and core team profiles (`docs/content-management.md`) [^evt-aaif-dallas-community-file-2ac4893aa049-e1fe43a4][^evt-aaif-dallas-community-file-509a7fef8a34-033bfcc9].

The web presence interfaces with community event workflows defined in [community event operations](../skills/community-event-operations.md).

# Lifecycle History
- Merged via PR #2 to establish the initial static summit web application, automated content validation, and CloudFront/S3 infrastructure [^evt-aaif-dallas-community-pr-2].

# References
- GitHub PR #2: feat: build static Agentic AI Summit site (https://github.com/aaif/aaif-dallas-community/pull/2)

[^evt-aaif-dallas-community-file-28802fbf11c8-a0805ead]: https://github.com/aaif/aaif-dallas-community/blob/9ee767202ead7d87455fcc04e6638836501625f3/.github/workflows/deploy.yml
[^evt-aaif-dallas-community-file-2ac4893aa049-e1fe43a4]: https://github.com/aaif/aaif-dallas-community/blob/9ee767202ead7d87455fcc04e6638836501625f3/docs/content-management.md
[^evt-aaif-dallas-community-file-509a7fef8a34-033bfcc9]: https://github.com/aaif/aaif-dallas-community/blob/9ee767202ead7d87455fcc04e6638836501625f3/public/images/core-team/README.md
[^evt-aaif-dallas-community-file-725780e0f599-e0afb449]: https://github.com/aaif/aaif-dallas-community/blob/9ee767202ead7d87455fcc04e6638836501625f3/.github/workflows/content-change.yml
[^evt-aaif-dallas-community-file-b4bb79555894-8bac897f]: https://github.com/aaif/aaif-dallas-community/blob/9ee767202ead7d87455fcc04e6638836501625f3/infrastructure/static-site.yml
[^evt-aaif-dallas-community-pr-2]: https://github.com/aaif/aaif-dallas-community/pull/2
