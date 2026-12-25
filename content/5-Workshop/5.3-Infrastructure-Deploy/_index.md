---
title: "Infrastructure Deployment"
date: 2026-12-25
weight: 3
pre: "<b>5.3 </b>"
---

## 1. Prepare Optional Variables (`infra/terraform.tfvars`)

Copy the example file (note: `terraform.tfvars` is gitignored so secrets are never committed):

```powershell
Copy-Item infra\terraform.tfvars.example infra\terraform.tfvars
```

Key settings:
- `enable_cloudfront = true` *(default — deploys CloudFront + OAC + 7 security headers + `/s` short share route)*
- `alert_email = ""` *(optional — fill in during Step 5.4)*
- `google_client_id` / `google_client_secret` *(optional — fill in during Step 5.4)*

{{% notice info %}}
**Zero Circular Dependency Design:** `aws_apigatewayv2_api` intentionally omits `cors_configuration` and is **not** a CloudFront origin. Instead, `vault-api` handles CORS headers and `OPTIONS /{proxy+}` using `FRONTEND_URL`, allowing CloudFront's CSP `connect-src` to lock onto exact hosts.
{{% /notice %}}

## 2. Initialize, Validate & Apply Terraform

```powershell
terraform -chdir=infra init
terraform -chdir=infra fmt -check -recursive
terraform -chdir=infra validate
terraform -chdir=infra plan -out=tfplan
terraform -chdir=infra apply tfplan
Remove-Item infra\tfplan -ErrorAction SilentlyContinue
```

## 3. Record Terraform Outputs

Save the printed outputs for the next step:
- `frontend_url` (e.g., `https://d33xeyhfe7hgdr.cloudfront.net`)
- `cloudfront_distribution_id` (e.g., `ERI1AL6LW71I5`)
- `api_base_url` (e.g., `https://pgcxlul9gh.execute-api.ap-south-1.amazonaws.com`)
- `github_callback_url` (`<api_base_url>/auth/github/callback`)
- `cognito_domain_url` (`https://unoriginal-files-<ACCOUNT_ID>.auth.ap-south-1.amazoncognito.com`)

## 4. Invalidate CloudFront After Frontend Updates

Whenever static frontend files or `config.js` change:

```powershell
aws cloudfront create-invalidation `
  --distribution-id <CLOUDFRONT_DISTRIBUTION_ID> `
  --paths "/*" `
  --profile unoriginal-files
```
