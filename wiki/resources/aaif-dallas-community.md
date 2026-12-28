---
type: resource
title: AAIF Dallas Community Summit Site
description: Static summit web architecture, React frontend, and zero-action AWS S3/CloudFront
  OIDC deployment pipeline powering the AAIF Dallas Community.
resource: https://github.com/aaif/aaif-dallas-community/pull/3
tags:
- community
- summit
- react
- vite
- aws
- cloudfront
- oidc
- github-actions
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:14:16.963269+00:00'
sources:
- id: evt-aaif-dallas-community-pr-3
  resource: https://github.com/aaif/aaif-dallas-community/pull/3
  author: npgovintarajan
  last_modified: '2026-11-23T06:06:24+00:00'
---

# Overview

The AAIF Dallas Community Summit site is a static web application and deployment pipeline supporting the AAIF Dallas Agentic AI Summit.[^evt-aaif-dallas-community-pr-3] Built using React, TypeScript, and Vite, the platform renders structured community assets—including speaker directories, committee rosters, event schedules, resource indexes, and ticketing integration via Luma—from validated JSON content schemas while adhering to AAIF brand standards.[^evt-aaif-dallas-community-pr-3] To satisfy strict organizational security policies that forbid external third-party GitHub Actions, deployment is driven entirely through runner-native toolchains and cryptographic OpenID Connect (OIDC) authentication against Amazon Web Services (AWS).[^evt-aaif-dallas-community-pr-3]

# Architecture / Specification

## Frontend Stack and Content Pipeline
The summit site frontend is implemented with React, TypeScript, and Vite, relying on local JSON schema validation and UI testing suites to verify speaker, schedule, and team datasets prior to artifact compilation.[^evt-aaif-dallas-community-pr-3] Ticketing workflows interface directly through a Luma checkout button integration, while visual assets are structured in type-specific local directories conforming to Foundation standards.[^evt-aaif-dallas-community-pr-3]

## Zero-Third-Party CI/CD Workflow
To comply with foundation and organizational policies prohibiting third-party GitHub Actions (such as `actions/checkout`, `actions/setup-node`, or `aws-actions/configure-aws-credentials`), the workflow executes without any `uses:` declarations.[^evt-aaif-dallas-community-pr-3] The automation leverages exclusively runner-provided tooling:
- **Repository Checkout**: Authenticated `git fetch` operations over GitHub Actions tokens.[^evt-aaif-dallas-community-pr-3]
- **Runtime Environment**: System Node.js 22 resolved directly from the runner tool cache.[^evt-aaif-dallas-community-pr-3]
- **Release Verification**: Strict execution of `npm ci`, static typing, linting, UI unit tests, and Vite build generation.[^evt-aaif-dallas-community-pr-3]
- **Authentication**: Native `curl` and `jq` invocation exchanging the GitHub OIDC token against AWS Security Token Service (`aws sts assume-role-with-web-identity`) without storing persistent credentials.[^evt-aaif-dallas-community-pr-3]
- **Asset Deployment**: Synchronized file distribution via `aws s3 sync` and cache clearance via `aws cloudfront create-invalidation`.[^evt-aaif-dallas-community-pr-3]

## AWS Infrastructure and Trust Boundaries
Production deployment targets an immutable AWS infrastructure defined via CloudFormation:
- **Hosting and Delivery**: A private, versioned Amazon S3 origin accessed exclusively through CloudFront Origin Access Control (OAC), fronted by AWS Certificate Manager (ACM) SSL/TLS certificates provisioned in `us-east-1`.[^evt-aaif-dallas-community-pr-3]
- **DNS Mediation**: Cloudflare manages external DNS records pointing directly to the CloudFront distribution domain name without AWS Route 53 dependencies.[^evt-aaif-dallas-community-pr-3]
- **OIDC IAM Role Trust**: Deployment execution is gated by the protected `production` environment, requiring an exact repository subject claim (`repo:aaif@244048685/aaif-dallas-community@1468153719:environment:production`) and audience `sts.amazonaws.com`.[^evt-aaif-dallas-community-pr-3] IAM role permissions are restricted to bucket-scoped object mutations and distribution invalidation requests.[^evt-aaif-dallas-community-pr-3]

# Lifecycle History
Initial summit site implementation and zero-action OIDC AWS deployment automation were proposed and merged into the repository via PR #3.[^evt-aaif-dallas-community-pr-3]

# References
- [AAIF Dallas Community Summit PR #3](https://github.com/aaif/aaif-dallas-community/pull/3)
- [Brand Guidelines](../guidelines/brand-guidelines.md)
- [Community Event Operations](../skills/community-event-operations.md)

[^evt-aaif-dallas-community-pr-3]: https://github.com/aaif/aaif-dallas-community/pull/3
