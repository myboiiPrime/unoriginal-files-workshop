---
title: "Unoriginal Files — Secure File Vault Workshop"
date: 2026-12-26
weight: 1
chapter: false
---

# Unoriginal Files — Secure File Vault Workshop

Welcome to the report and step-by-step deployment workshop for **Unoriginal Files**, a **$0.00/hour idle-cost, 100% serverless Secure File Vault & File Transfer** web application on **AWS (`ap-south-1`, Mumbai)**.

{{% notice info %}}
**Live Production Vault:** [https://d33xeyhfe7hgdr.cloudfront.net](https://d33xeyhfe7hgdr.cloudfront.net)
**Source Code Repository:** [https://github.com/myboiiPrime/unoriginal-files](https://github.com/myboiiPrime/unoriginal-files)
**Author / Contact:** `ducanh0560@gmail.com` (`myboiiPrime`)
{{% /notice %}}

## The 3 Security Pillars

| Pillar | Key Controls |
| :--- | :--- |
| **1. User-Side** | CloudFront HTTPS (`301`) + **7 Strict Security Headers** (HSTS preload, CSP `default-src 'self'`, `DENY`, `nosniff`, `no-referrer`, `Permissions-Policy`, `COOP`) · Cognito PKCE (`Email/Password` + `Google`) · GitHub OAuth broker Lambda · **60s hard-capped** S3 presigned URLs · `/s#<16-char>` fragment share links |
| **2. Server-Side** | API Gateway HTTP API v2 **Cognito JWT Authorizer** on `/files*` · Separate **least-privilege Lambda IAM roles** (zero `*` wildcards) · **3 private S3 buckets** (BPA 4×true, OAC, `AES256`, HTTPS-only Deny) · DynamoDB `PAY_PER_REQUEST` with **TTL & SHA-256 secret hashing** · **6 CloudWatch Alarms → Amazon SNS** email alerts |
| **3. Package-Side** | Minimal exact-pinned `@aws-sdk/*` (`3.1194.0`, `package-lock.json`, **0 `npm audit` vulns**) · Deterministic forward-slash ZIP packager · **AWS Signer (`AWSLambda-SHA384-ECDSA`)** enforced on all Lambdas |

## Report Navigation

| Section | Description |
| :--- | :--- |
| **[1. Worklog](/1-worklog/)** | Chronological build and deployment milestones |
| **[2. Proposal](/2-proposal/)** | Problem Statement, Proposed Solution, Workflows, AWS Services & Cost |
| **[3. Blogs Posted](/3-blogsposted/)** | Published technical articles and notes |
| **[4. Events Participated](/4-eventparticipated/)** | AWS community events and participation proof |
| **[5. Workshop](/5-workshop/)** | **Complete step-by-step deployment, OAuth, verification & cleanup guide** |
| **[6. Self-Evaluation](/6-self-evaluation/)** | Technical lessons learned and self-assessment |
| **[7. Feedback](/7-feedback/)** | Feedback and future improvements |
| **[8. References](/8-references/)** | Official AWS docs, Terraform, and project links |
