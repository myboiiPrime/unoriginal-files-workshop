---
title: "Verification & Security Testing"
date: 2026-12-25
weight: 5
pre: "<b>5.5 </b>"
---

## 1. Automated Static & Unit Verification

Run the built-in test suites from the repository root:

```powershell
npm test --prefix backend
node security-qa/verify-security.mjs
```

Expected results:
- `npm test --prefix backend` → **20/20 PASS** (3 suites)
- `node security-qa/verify-security.mjs` → **19/19 PASS** (zero hourly-cost resources, `ap-south-1` only, IAM zero wildcards, CloudFront OAC + 7 headers, strict CSP/XSS frontend checks, deterministic ZIPs, AWS Signer `Enforce`)

## 2. Live HTTPS, OAC & API Smoke Checks

| Check | Expected | Verified Result |
| :--- | :--- | :--- |
| `http://<cloudfront>/` | `301` → `https://` | **PASS** |
| `https://<cloudfront>/` | `200` + all 7 security headers | **PASS** |
| `https://<cloudfront>/s` | `200` `text/html` (`/js/share.js` + 7 headers) | **PASS** |
| `https://<cloudfront>/config.js` | `200`, `googleEnabled: true`, `githubEnabled: true` | **PASS** |
| Direct S3 frontend URL | `403 AccessDenied` (OAC enforced) | **PASS** |
| `GET /health` | `200 {"status":"ok"}` + exact CORS origin | **PASS** |
| `OPTIONS /files` | `204` preflight CORS match | **PASS** |
| `GET /files` (no JWT) | `401 Unauthorized` | **PASS** |
| `GET /auth/github/start` | `302` GitHub OAuth + `__Host-gh_state` cookie | **PASS** |

## 3. End-to-End Browser Flow

1. Open [https://d33xeyhfe7hgdr.cloudfront.net](https://d33xeyhfe7hgdr.cloudfront.net) and sign in with **Email/Password**, **Google**, or **GitHub**.
2. Drag & drop a file → watch the XHR `<progress>` bar reach `100%` → verify the file appears in the table.
3. Click **Share** (`maxDownloads = 1`) → copy the compact `/s#<16-char>` link → open in an incognito window:
   - 1st download → succeeds (`200`, `attachment`).
   - 2nd download → blocked (`410 gone`).
4. Click **Delete** → file is removed from S3 and DynamoDB, and the share link returns `404`.

## 4. Observability: Logs, Metrics & Alerts

Verify all three measurement pillars (**Log**, **Metric**, **Alert**) directly via AWS CLI (`ap-south-1`):

### Logs (14-Day Retention, Secret-Redacted JSON)

```powershell
# Lambda execution logs (tokens, secrets, cookies, presigned URLs are automatically redacted)
aws logs tail /aws/lambda/unoriginal-files-vault-api --since 15m --profile unoriginal-files --region ap-south-1
aws logs tail /aws/lambda/unoriginal-files-github-oauth --since 15m --profile unoriginal-files --region ap-south-1

# API Gateway HTTP API v2 JSON access logs
aws logs tail /aws/apigateway/unoriginal-files-api --since 15m --profile unoriginal-files --region ap-south-1
```

### Metrics (API Gateway & Lambda)

```powershell
$start = (Get-Date).ToUniversalTime().AddHours(-1).ToString("yyyy-MM-ddTHH:mm:ssZ")
$end   = (Get-Date).ToUniversalTime().ToString("yyyy-MM-ddTHH:mm:ssZ")

# API Gateway request count, 4xx, and 5xx metrics
aws cloudwatch get-metric-statistics --namespace AWS/ApiGateway --metric-name Count `
  --dimensions Name=ApiId,Value=pgcxlul9gh Name=Stage,Value='$default' `
  --start-time $start --end-time $end --period 300 --statistics Sum `
  --profile unoriginal-files --region ap-south-1

# Lambda invocations, duration, and error metrics
aws cloudwatch get-metric-statistics --namespace AWS/Lambda --metric-name Errors `
  --dimensions Name=FunctionName,Value=unoriginal-files-vault-api `
  --start-time $start --end-time $end --period 300 --statistics Sum `
  --profile unoriginal-files --region ap-south-1
```

### Alerts (6 CloudWatch Alarms → Amazon SNS)

```powershell
aws cloudwatch describe-alarms --alarm-name-prefix "unoriginal-files-" `
  --query "MetricAlarms[].{Name:AlarmName,State:StateValue,Metric:MetricName,Threshold:Threshold}" `
  --output table --profile unoriginal-files --region ap-south-1
```

All 6 alarms (`api-4xx-spike`, `api-5xx`, `vault-api-errors`, `vault-api-throttles`, `github-oauth-errors`, `github-oauth-throttles`) report **`OK`** and route notifications to the `unoriginal-files-security-alerts` SNS topic (see redacted email proof in [5.4 OAuth & SNS Alert Setup](/5-workshop/5.4-oauth-and-alerts/)).
