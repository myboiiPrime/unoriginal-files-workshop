---
title: "Worklog"
date: 2026-12-26
weight: 1
chapter: true
pre: "<b>1. </b>"
---

### Chapter 1

# Worklog

Chronological record of milestones completed while designing, building, securing, verifying, and deploying **Unoriginal Files**.

| Milestone | Key Activities | Outcome |
| :--- | :--- | :--- |
| **Architecture & Spec** | Designed 3-Pillar serverless architecture (`ap-south-1`, `$0/hr`), cycle-breaking CORS design, DynamoDB single-table schema, and 13 HTTP API v2 routes. | Binding specification & ADRs completed. |
| **Infrastructure as Code** | Authored modular Terraform stack (`hashicorp/aws ~> 6.0`): 3 private S3 buckets, CloudFront + OAC + 7 security headers, Cognito, API GW JWT authorizer, least-privilege IAM, AWS Signer `Enforce`, CloudWatch & SNS. | `terraform fmt -check` & `validate` passed. |
| **Backend & Packaging** | Built Node.js 24 ESM Lambdas (`vault-api`, `github-oauth`, fallback `frontend-serve`), exact-pinned `@aws-sdk/*` (`3.1194.0`), deterministic ZIP packager, offline unit tests. | **20/20** unit tests PASS · **0** `npm audit` vulns. |
| **Frontend & Security QA** | Built strict-CSP Dark-First static web UI (zero CDNs, XHR `<progress>` upload, native `<dialog>` modals, `/s#<16-char>` share links) and automated security verifier. | **19/19** security checks PASS. |
| **Live AWS Deployment** | Deployed in `ap-south-1`, verified CloudFront cutover, activated GitHub OAuth (SSM) & Google Sign-In (Cognito IdP), confirmed SNS alert email delivery. | **8/8** live smoke tests PASS · **6/6** alarms `OK`. |
| **Documentation & Publishing** | Prepared project proposal, Draw.io architecture XML, formal Word/PDF report, pushed source repo to GitHub, and published this Hugo Learn workshop site. | Live on GitHub Pages. |
