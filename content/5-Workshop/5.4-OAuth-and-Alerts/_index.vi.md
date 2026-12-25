---
title: "Cấu hình OAuth & Cảnh báo SNS"
date: 2026-12-26
weight: 4
pre: "<b>5.4 </b>"
---

## 1. Bật đăng nhập bằng GitHub (SSM Parameter Store)

1. Mở [GitHub Developer Settings → OAuth Apps](https://github.com/settings/developers) và nhấn **New OAuth App**.
2. Điền đúng thông tin:
   - **Homepage URL:** `<frontend_url>` (ví dụ `https://d33xeyhfe7hgdr.cloudfront.net`)
   - **Redirect URI:** `<api_base_url>/auth/github/callback` *(không bật wildcard matching)*
3. Lưu **Client ID**, tạo **Client Secret**, rồi lưu vào SSM (`ap-south-1`):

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

*(Terraform dùng `lifecycle { ignore_changes = [value] }`, nên các lần `terraform apply` sau sẽ không ghi đè secret của bạn.)*

## 2. Bật đăng nhập bằng Google (Cognito Identity Provider)

1. Mở [Google Cloud Console → Auth Platform → Clients](https://console.cloud.google.com/auth/clients) và tạo **OAuth client ID** loại **Web application**.
2. Cấu hình:
   - **Authorized JavaScript origins** (thêm từng dòng riêng, không dấu `/` cuối):
     - `https://d33xeyhfe7hgdr.cloudfront.net`
     - `https://unoriginal-files-<ACCOUNT_ID>.auth.ap-south-1.amazoncognito.com`
   - **Authorized redirect URI:**
     - `https://unoriginal-files-<ACCOUNT_ID>.auth.ap-south-1.amazoncognito.com/oauth2/idpresponse`
3. Thêm `google_client_id` và `google_client_secret` vào `infra/terraform.tfvars` (đã gitignore), chạy `terraform -chdir=infra apply` và xóa cache `/config.js` trên CloudFront.

## 3. Bật email cảnh báo bảo mật SNS

1. Thêm `alert_email = "your-email@example.com"` vào `infra/terraform.tfvars`.
2. Chạy `terraform -chdir=infra apply`.
3. Mở email **AWS Notification - Subscription Confirmation** và nhấn **Confirm subscription**.
4. Gửi email kiểm tra:

```powershell
aws sns publish `
  --topic-arn "<SNS_TOPIC_ARN>" `
  --subject "[Unoriginal Files] Security Alert Pipeline Verified" `
  --message "SNS alerts are active for all 6 CloudWatch alarms." `
  --profile unoriginal-files --region ap-south-1
```

![Email cảnh báo SNS đã xác minh (đã che link hủy đăng ký)](/images/sns-alert-proof-redacted.png)
