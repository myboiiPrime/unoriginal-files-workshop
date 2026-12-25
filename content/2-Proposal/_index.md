---
title: "Proposal"
date: 2026-12-25
weight: 2
chapter: true
pre: "<b>2. </b>"
---

### Chapter 2

# Project Proposal — Unoriginal Files

## Project Information

| Field | Value |
| :--- | :--- |
| **Project Name** | Unoriginal Files — Serverless Secure File Vault & File Transfer |
| **AWS Region** | `ap-south-1` (Mumbai) |
| **AWS Account ID** | `<ACCOUNT_ID>` *(masked)* |
| **Source Code Repository** | [https://github.com/myboiiPrime/unoriginal-files](https://github.com/myboiiPrime/unoriginal-files) |
| **Live Production URL** | [https://d33xeyhfe7hgdr.cloudfront.net](https://d33xeyhfe7hgdr.cloudfront.net) |
| **Idle Cost** | **$0.00 / hour** (100% serverless) |
| **Author / Contact** | `ducanh0560@gmail.com` (`myboiiPrime`) |

---

## 1. Problem Statement

Small teams and students often share sensitive files using insecure ad-hoc links, public S3 buckets, missing security headers, unverified dependencies, or costly always-on servers (EC2/RDS/NAT Gateway/ALB). This project solves four core gaps:

1. **User-Side Risks:** Plain HTTP endpoints, missing CSP/HSTS/clickjacking headers, and tokens leaking in browser history or `Referer` logs.
2. **Server-Side Risks:** Public buckets, wildcard IAM policies, long-lived download URLs, and unauthenticated API endpoints.
3. **Package-Side Risks:** Unpinned npm dependencies, transitive CVEs, non-reproducible zips, and unsigned Lambda code.
4. **Idle Cloud Cost:** Continuous hourly billing on traditional VM/database stacks even with zero traffic.

---

## 2. Proposed Solution

**Unoriginal Files** delivers a **$0.00/hr idle-cost, 100% serverless** Secure File Vault in **`ap-south-1`** built with **Terraform (`>= 1.6`, `hashicorp/aws ~> 6.0`)**, **Node.js 24 ESM (ARM64) Lambdas**, and a **strict-CSP, zero-CDN Dark-First static web UI**.

![Unoriginal Files Serverless Architecture](/images/architecture-diagram.jpg)

- **User-Side Pillar:** CloudFront HTTPS (`301`) + 7 strict security headers (HSTS preload, CSP `default-src 'self'`, `DENY`, `nosniff`, `no-referrer`, `Permissions-Policy`, `COOP`), Cognito PKCE (`Email/Password` + `Google`), GitHub OAuth broker Lambda (`__Host-gh_state` + 60s single-use fragment code), 60s hard-capped S3 presigned URLs, and `/s#<16-char>` fragment share links.
- **Server-Side Pillar:** API Gateway HTTP API v2 Cognito JWT Authorizer on `/files*`, separate least-privilege IAM roles (zero `*` wildcards), 3 private S3 buckets (BPA 4×true, OAC, `AES256`, HTTPS-only Deny), DynamoDB `PAY_PER_REQUEST` with TTL & SHA-256 secret hashing, and 6 CloudWatch Alarms → Amazon SNS.
- **Package-Side Pillar:** 6 exact-pinned `@aws-sdk/*` packages (`3.1194.0`, `package-lock.json`, `0` `npm audit` vulnerabilities), deterministic forward-slash ZIP packager, and **AWS Signer (`AWSLambda-SHA384-ECDSA`)** enforced on all Lambdas.

---

## 3. End-to-End Workflow

1. **Static Delivery (OAC):** Browser accesses CloudFront HTTPS → SigV4 OAC reads private S3 frontend bucket (`403` on direct S3 access) and attaches all 7 security headers.
2. **Cognito PKCE & Google Sign-In:** SPA executes `S256` PKCE against Cognito Hosted UI (`identity_provider=Google` for Google), scrubs `/callback.html` immediately via `history.replaceState`, and stores tab-scoped tokens in `sessionStorage` (no refresh tokens).
3. **GitHub OAuth Broker:** `GET /auth/github/start` sets `__Host-gh_state` and writes SHA-256 state to DynamoDB; callback validates state + primary verified email + `custom:github_id` guard, authenticates via Cognito broker client, and exchanges a 60s single-use `#github_code=`.
4. **Two-Step 60s Presigned Upload:** `POST /files/upload-url` returns a 60s `PutObject` URL (`PENDING`, 1h TTL) → browser uploads directly to S3 via XHR `<progress>` (stripping `Authorization`) → `POST /files/{fileId}/complete` checks exact size via `HeadObject` and marks `ACTIVE` (7d TTL).
5. **Download, Delete & `/s#<16-char>` Share Links:** Downloads issue 60s `attachment` presigned URLs. Deletes cascade through `GSI1`. Share links keep 96-bit tokens strictly inside the `#` fragment and enforce atomic download limits (`410 gone` when exhausted/expired).

---

## 4. AWS Service Responsibilities

| Service | Resource / Name | Responsibility |
| :--- | :--- | :--- |
| **Amazon CloudFront** | `ERI1AL6LW71I5` | Global HTTPS CDN, OAC SigV4, 7 strict security headers |
| **Amazon S3 (×3)** | `unoriginal-files-{frontend,vault,artifacts}-<ACCOUNT_ID>` | Private UI + `/s`, encrypted user files (8d expiry), versioned Lambda ZIPs |
| **Amazon Cognito** | `ap-south-1_48i23mmz0` | Email/Password PKCE, Google IdP, GitHub broker client, JWT issuer |
| **API Gateway HTTP API v2** | `pgcxlul9gh` (13 routes) | JWT authorizer on `/files*`, throttling (50/25), JSON access logs |
| **AWS Lambda (×2)** | `vault-api`, `github-oauth` | `nodejs24.x`, `arm64`, 256 MB, signed & least-privilege |
| **Amazon DynamoDB** | `unoriginal-files-vault` | `PAY_PER_REQUEST`, PITR, SSE, TTL `expiresAt`, `GSI1`, SHA-256 hashes |
| **AWS IAM** | 2 dedicated roles | `aws:SourceAccount` trust, zero `*` wildcards |
| **AWS Signer** | `unoriginal_files_lambda` | `AWSLambda-SHA384-ECDSA`, `Enforce` mode |
| **SSM Parameter Store** | `/unoriginal-files/github/*` | GitHub `client_id` (`String`) & `client_secret` (`SecureString`) |
| **CloudWatch & SNS** | 6 alarms → `unoriginal-files-security-alerts` | 14d redacted logs, 4xx/5xx/error/throttle email alerts |

---

## 5. Cost Estimate (`ap-south-1`)

**Idle Hourly Cost:** **$0.00 / hour** (vs. `$75–$120+/month` for always-on EC2 + RDS + NAT Gateway + ALB).

| Service | Free Tier Allowance | Est. Monthly Workshop Cost |
| :--- | :--- | :---: |
| CloudFront | 1 TB out + 10M requests/mo | **$0.00** |
| S3 (×3) | 5 GB, 20k GET, 2k PUT (8d auto-expiry) | **$0.00 – $0.02** |
| Cognito | 10,000 MAUs/mo | **$0.00** |
| API Gateway HTTP API v2 | 1M requests/mo | **$0.00 – $0.06** |
| Lambda (ARM64) | 1M requests + 400k GB-s/mo | **$0.00** |
| DynamoDB (on-demand) | 25 GB storage | **$0.00 – $0.10** |
| AWS Signer & SSM Standard | Free | **$0.00** |
| CloudWatch & SNS Email | 5 GB logs, 10 alarms, 1,000 emails/mo | **$0.00** |
| **Total** | **100% Serverless** | **~$0.00 – $0.18 / mo** |
