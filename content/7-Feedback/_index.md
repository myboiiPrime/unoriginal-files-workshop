---
title: "Feedback"
date: 2026-12-26
weight: 7
chapter: true
pre: "<b>7. </b>"
---

### Chapter 7

# Feedback & Next Steps

Notes on potential future improvements after completing the workshop:

- Add optional automated malware scanning for uploaded S3 objects (e.g., S3 GuardDuty Malware Protection where supported and budgeted).
- Migrate deprecated `hash_key`/`range_key` attributes in `infra/dynamodb.tf` to the newer `key_schema` block syntax in AWS Provider v6.
- Add automated end-to-end Playwright browser tests covering Cognito PKCE, Google, and GitHub sign-in flows.
