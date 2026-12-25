---
title: "OAuth & SNS Alert Setup"
date: 2026-12-26
weight: 4
pre: "<b>5.4 </b>"
---

## 1. Enable Sign in with GitHub (SSM Parameter Store)

1. Open [GitHub Developer Settings → OAuth Apps](https://github.com/settings/developers) and click **New OAuth App**.
2. Fill in:
   - **Homepage URL:** `<frontend_url>` (e.g., `https://d33xeyhfe7hgdr.cloudfront.net`)
   - **Redirect URI:** `<api_base_url>/auth/github/callback` *(leave wildcard matching unchecked)*
3. Register the app, copy the **Client ID**, generate a **Client Secret**, and store both in SSM (`ap-south-1`):

```powershell
aws ssm put-parameter `
  --name "/unoriginal-files/github/client_id" `
  --type "String" `
  --value "<GITHUB_CLIENT_ID>" `
  --overwrite --profile unoriginal-files --region ap-south-1

aws ssm put-parameter `
  --name "/unoriginal-files/github/client_secret" `
  --type "SecureString" `
  --value "<GITHUB_CLIENT_SECRET>" `
  --overwrite --profile unoriginal-files --region ap-south-1
```

*(Terraform uses `lifecycle { ignore_changes = [value] }`, so future `terraform apply` runs will never overwrite your secrets.)*

## 2. Enable Continue with Google (Cognito Identity Provider)

1. Open [Google Cloud Console → Auth Platform → Clients](https://console.cloud.google.com/auth/clients) and create an **OAuth client ID** of type **Web application**.
2. Configure:
   - **Authorized JavaScript origins** (add separately, no trailing `/`):
     - `https://d33xeyhfe7hgdr.cloudfront.net`
     - `https://unoriginal-files-<ACCOUNT_ID>.auth.ap-south-1.amazoncognito.com`
   - **Authorized redirect URI:**
     - `https://unoriginal-files-<ACCOUNT_ID>.auth.ap-south-1.amazoncognito.com/oauth2/idpresponse`
3. Add `google_client_id` and `google_client_secret` to your gitignored `infra/terraform.tfvars`, run `terraform -chdir=infra apply`, and invalidate `/config.js` on CloudFront.

## 3. Enable SNS Security Alert Emails

1. Add `alert_email = "your-email@example.com"` to `infra/terraform.tfvars`.
2. Run `terraform -chdir=infra apply`.
3. Open the **AWS Notification - Subscription Confirmation** email and click **Confirm subscription**.
4. Verify delivery:

```powershell
aws sns publish `
  --topic-arn "<SNS_TOPIC_ARN>" `
  --subject "[Unoriginal Files] Security Alert Pipeline Verified" `
  --message "SNS alerts are active for all 6 CloudWatch alarms." `
  --profile unoriginal-files --region ap-south-1
```

![Verified SNS Security Alert Email (Redacted)](/images/sns-alert-proof-redacted.png)
