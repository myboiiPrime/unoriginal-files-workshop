---
title: "Self-Evaluation"
date: 2026-12-26
weight: 6
chapter: true
pre: "<b>6. </b>"
---

### Chapter 6

# Self-Evaluation

## Key Technical Takeaways

- **Breaking Terraform Dependency Cycles:** Learned to avoid CloudFront ⇄ API Gateway circular dependencies by handling CORS preflight (`OPTIONS /{proxy+}`) and exact origin headers inside `vault-api` Lambda rather than on API Gateway.
- **Defense in Depth Across 3 Pillars:** Applied strict CSP, short-lived 60s S3 presigned URLs, SHA-256 secret hashing, least-privilege IAM roles (zero `*` wildcards), exact-pinned dependencies (`0` audit vulnerabilities), and AWS Signer (`Enforce`) in one cohesive stack.
- **Working Within Managed AWS Guardrails:** Diagnosed the New AWS Experience single-Region (`ap-south-1`) SCP constraint preventing `us-east-1` ACM/KMS certificate issuance, built a toggleable `enable_cloudfront` fallback to unblock deployment, and made a security-first choice to keep managed guardrails intact.

## Summary Matrix

| Criteria | Rating | Notes |
| :--- | :--- | :--- |
| Security Architecture | Good | All 3 Security Pillars implemented & verified live |
| Infrastructure as Code | Good | Clean modular Terraform (`v1.17.3`, `aws ~> 6.0`) |
| Testing & Automation | Good | 20/20 unit tests, 19/19 security checks, 8/8 live checks |
| Cost Optimization | Good | `$0.00/hr` idle cost, 8-day S3 expiry, DynamoDB TTL |
