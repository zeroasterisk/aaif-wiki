---
type: resource
title: AAIF Dallas Community Summit Architecture
description: Static summit web architecture, AWS CloudFront/S3 infrastructure, action-free
  CI/CD pipelines, and typed JSON content management.
resource: https://github.com/aaif/aaif-dallas-community/blob/9ee767202ead7d87455fcc04e6638836501625f3/.github/workflows/ci.yml
tags:
- aaif-dallas
- summit
- static-site
- aws
- security
- ci-cd
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:38:26.397058+00:00'
sources:
- id: evt-aaif-dallas-community-file-b803fcb7f17e-191eb2a9
  resource: https://github.com/aaif/aaif-dallas-community/blob/9ee767202ead7d87455fcc04e6638836501625f3/.github/workflows/ci.yml
  author: Govindaraj Palanisamy
  last_modified: '2026-11-23T00:02:12-06:00'
- id: evt-aaif-dallas-community-pr-3
  resource: https://github.com/aaif/aaif-dallas-community/pull/3
  author: npgovintarajan
  last_modified: '2026-11-23T06:06:24+00:00'
- id: evt-aaif-dallas-community-file-2ac4893aa049-06fec77f
  resource: https://github.com/aaif/aaif-dallas-community/blob/24ebb2a684859fb75ac4f040d07a4e99aa7ce52f/docs/content-management.md
  author: Govindaraj Palanisamy
  last_modified: '2026-11-23T05:22:51-06:00'
- id: evt-aaif-dallas-community-pr-5
  resource: https://github.com/aaif/aaif-dallas-community/pull/5
  author: npgovintarajan
  last_modified: '2026-11-23T12:09:57+00:00'
- id: evt-aaif-dallas-community-pr-7
  resource: https://github.com/aaif/aaif-dallas-community/pull/7
  author: npgovintarajan
  last_modified: '2026-11-23T12:29:49+00:00'
---

# Overview

The AAIF Dallas Community Summit platform is a static-first web application and deployment architecture serving the annual Agentic AI Summit organized by the AAIF Dallas community[^evt-aaif-dallas-community-pr-3]. Built with React, TypeScript, and Vite, the platform hosts event schedules, speaker directories, community partner registries, and sponsorship workflows using structured JSON data schemas without reliance on a dynamic backend server[^evt-aaif-dallas-community-pr-3][^evt-aaif-dallas-community-file-2ac4893aa049-06fec77f].

Security governance for the project mandates zero third-party GitHub Actions, enforcing pure runner-native tooling for continuous integration and AWS OpenID Connect (OIDC) authenticated releases[^evt-aaif-dallas-community-pr-3][^evt-aaif-dallas-community-file-b803fcb7f17e-191eb2a9]. Content updates are strictly managed through reviewed pull requests with strict validation schemas that prohibit the inclusion of private attendee data or credential artifacts[^evt-aaif-dallas-community-file-2ac4893aa049-06fec77f].

# Architecture / Specification

## Action-Free Continuous Integration

In compliance with foundation organizational security policies prohibiting third-party GitHub Actions (such as `actions/checkout`, `actions/setup-node`, and `aws-actions/configure-aws-credentials`), workflows in the repository run exclusively using native runner binaries and scripts[^evt-aaif-dallas-community-pr-3]:

- **Authenticated Checkout**: Executes detached shallow fetches via runner `git` using `GITHUB_TOKEN` basic authorization headers rather than external checkout actions[^evt-aaif-dallas-community-file-b803fcb7f17e-191eb2a9].
- **Runtime Discovery**: Locates the pre-installed Node.js 22 runtime directly from `$RUNNER_TOOL_CACHE/node` without external bootstrap actions[^evt-aaif-dallas-community-file-b803fcb7f17e-191eb2a9].
- **Verification Pipeline**: Runs `npm ci`, `npm run validate:content`, `npm run lint`, `npm run typecheck`, unit tests, and the Vite production build in sequence[^evt-aaif-dallas-community-file-b803fcb7f17e-191eb2a9].

## AWS Infrastructure and OIDC Deployment

The deployment target is provisioned via AWS CloudFormation without storing long-lived AWS secrets in GitHub[^evt-aaif-dallas-community-pr-3]:

- **Storage and CDN**: A private, versioned Amazon S3 origin fronted by Amazon CloudFront with Origin Access Control (OAC) and an S3 bucket policy restricted solely to the CloudFront distribution[^evt-aaif-dallas-community-pr-3].
- **Certificates and DNS**: CloudFront uses an AWS Certificate Manager (ACM) TLS certificate provisioned in `us-east-1`. Public DNS is managed externally via Cloudflare using CNAME flattening pointing to the CloudFront distribution domain without AWS Route 53 dependencies[^evt-aaif-dallas-community-pr-3].
- **OIDC Authentication**: Workflows request GitHub OIDC tokens using runner `curl` and `jq`, assuming short-lived AWS IAM roles via `aws sts assume-role-with-web-identity`[^evt-aaif-dallas-community-pr-3].
- **IAM Subject Binding**: The IAM role trust policy explicitly enforces repository and environment claim identity: `repo:aaif@244048685/aaif-dallas-community@1468153719:environment:production`[^evt-aaif-dallas-community-pr-3].
- **Privilege Scoping**: Deployment permissions are strictly limited to S3 object synchronization (`aws s3 sync`) and CloudFront cache invalidation (`aws cloudfront create-invalidation`)[^evt-aaif-dallas-community-pr-3].

## Content Architecture and Data Domains

Summit content is isolated in typed JSON files under `src/content/` governed by TypeScript schemas in `src/content/schema.ts`[^evt-aaif-dallas-community-file-2ac4893aa049-06fec77f]:

- `event.json`: Summit dates, metadata, and ticketing integration details.
- `schedule.json`: Multi-track session schedules, time boundaries, rooms, and presenter relationships.
- `speakers.json`: Presenter profiles and bidirectional session mappings.
- `partners.json` & `sponsors.json`: Organizing communities, partner organizations, sponsorship levels, packages, and sponsor contact forms[^evt-aaif-dallas-community-file-2ac4893aa049-06fec77f][^evt-aaif-dallas-community-pr-5][^evt-aaif-dallas-community-pr-7].
- `organizers.json` & `committees.json`: Operational workstreams, committee roles, and affiliations[^evt-aaif-dallas-community-file-2ac4893aa049-06fec77f].

Local assets are separated into strict asset subdirectories under `public/images/` (such as `partners/`, `communities/`, `sponsors/`, `speakers/`, `core-team/`, and `committee-team/`)[^evt-aaif-dallas-community-file-2ac4893aa049-06fec77f]. Repository rules strictly prohibit committing attendee CSVs, contact records, private API tokens, or unlicensed media[^evt-aaif-dallas-community-file-2ac4893aa049-06fec77f].

# Lifecycle History

- **PR #3 (Merged)**: Implemented the initial static summit application, strict action-free workflow pipelines, AWS CloudFormation S3/CloudFront infrastructure, and OIDC deployment trust configuration[^evt-aaif-dallas-community-pr-3].
- **PR #5 (Merged)**: Expanded sponsor tiers, logos, navigation, and agenda presentation[^evt-aaif-dallas-community-pr-5].
- **PR #7 (Merged)**: Refined sponsor intake guidance and form validation phrasing[^evt-aaif-dallas-community-pr-7].

# References

- Operational event skills: [community-event-operations](../skills/community-event-operations.md)
- Visual standards: [brand-guidelines](../guidelines/brand-guidelines.md)

[^evt-aaif-dallas-community-file-2ac4893aa049-06fec77f]: https://github.com/aaif/aaif-dallas-community/blob/24ebb2a684859fb75ac4f040d07a4e99aa7ce52f/docs/content-management.md
[^evt-aaif-dallas-community-file-b803fcb7f17e-191eb2a9]: https://github.com/aaif/aaif-dallas-community/blob/9ee767202ead7d87455fcc04e6638836501625f3/.github/workflows/ci.yml
[^evt-aaif-dallas-community-pr-3]: https://github.com/aaif/aaif-dallas-community/pull/3
[^evt-aaif-dallas-community-pr-5]: https://github.com/aaif/aaif-dallas-community/pull/5
[^evt-aaif-dallas-community-pr-7]: https://github.com/aaif/aaif-dallas-community/pull/7
