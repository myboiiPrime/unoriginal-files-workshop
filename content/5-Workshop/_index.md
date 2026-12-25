---
title: "Workshop"
date: 2026-12-25
weight: 5
chapter: true
pre: "<b>5. </b>"
---

### Chapter 5

# Workshop — Deploy the Secure File Vault

Follow this step-by-step guide to deploy, configure, verify, and tear down **Unoriginal Files** in **`ap-south-1` (Mumbai)** with **$0.00/hour idle cost** and all **3 Security Pillars** enabled.

![Unoriginal Files Architecture Diagram](/images/architecture-diagram.jpg)

## Workshop Modules

1. **[5.1 Prerequisites](/5-workshop/5.1-prerequisites/)** — Verify local tools, AWS plan & Signer availability, and clone the repository.
2. **[5.2 Backend & Package-Side Security](/5-workshop/5.2-backend-and-packaging/)** — Pinned `@aws-sdk/*`, `npm audit`, unit tests, and deterministic ZIP packaging.
3. **[5.3 Infrastructure Deployment](/5-workshop/5.3-infrastructure-deploy/)** — Deploy Terraform (`S3`, `CloudFront OAC`, `Cognito`, `API GW JWT`, `IAM`, `AWS Signer`, `CloudWatch/SNS`).
4. **[5.4 OAuth & SNS Alert Setup](/5-workshop/5.4-oauth-and-alerts/)** — Wire GitHub OAuth (SSM), Google Sign-In (Cognito IdP), and SNS security email alerts.
5. **[5.5 Verification & Security Testing](/5-workshop/5.5-verification-and-testing/)** — Run automated checks and live CloudFront, `/s#<16-char>`, OAuth, and SNS probes.
6. **[5.6 Resource Cleanup](/5-workshop/5.6-cleanup/)** — Safely empty all 3 S3 buckets (including versioned artifacts) and destroy the stack.

{{% notice info %}}
**Source Code:** [https://github.com/myboiiPrime/unoriginal-files](https://github.com/myboiiPrime/unoriginal-files)
**Live Reference Deployment:** [https://d33xeyhfe7hgdr.cloudfront.net](https://d33xeyhfe7hgdr.cloudfront.net)
{{% /notice %}}
