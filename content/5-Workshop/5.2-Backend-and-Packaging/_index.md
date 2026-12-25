---
title: "Backend & Package-Side Security"
date: 2026-12-26
weight: 2
pre: "<b>5.2 </b>"
---

This step enforces **Pillar 3 — Package-Side Security** before Terraform uploads or signs any Lambda deployment archive.

## 1. Exact-Pinned Minimal Dependencies

`backend/package.json` uses `"type": "module"`, zero `devDependencies`, `save-exact=true`, and **only 6 AWS SDK v3 packages** exact-pinned to `3.1194.0`:

- `@aws-sdk/client-cognito-identity-provider`
- `@aws-sdk/client-dynamodb`
- `@aws-sdk/client-s3`
- `@aws-sdk/client-ssm`
- `@aws-sdk/lib-dynamodb`
- `@aws-sdk/s3-request-presigner`

## 2. Install, Audit, Test & Deterministically Package

```powershell
cd backend
npm ci --ignore-scripts
npm audit --audit-level=moderate
npm test
npm run package
cd ..
```

Expected output:
- `npm audit --audit-level=moderate` → **`found 0 vulnerabilities`** (`38` packages)
- `npm test` → **`20 passed, 0 failed`** (3 offline suites using dependency injection: `vault-api`, `github-oauth`, `frontend-serve`)
- `npm run package` → produces deterministic forward-slash ZIP archives in `backend/dist/`:
  - `vault-api.zip`
  - `github-oauth.zip`
  - `frontend-serve.zip`

{{% notice tip %}}
Running `npm run package` twice produces the **exact same SHA-256 digest** because `scripts/package.mjs` sorts entries, normalizes paths to `/`, and fixes DOS timestamps instead of relying on `Compress-Archive`.
{{% /notice %}}
