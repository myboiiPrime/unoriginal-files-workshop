---
title: "Triển khai hạ tầng Terraform"
date: 2026-12-26
weight: 3
pre: "<b>5.3 </b>"
---

## 1. Chuẩn bị file biến (`infra/terraform.tfvars`)

Sao chép file mẫu (`terraform.tfvars` đã được `.gitignore` để không lộ secret):

```powershell
Copy-Item infra\terraform.tfvars.example infra\terraform.tfvars
```

Các tùy chọn chính:
- `enable_cloudfront = true` *(mặc định — tạo CloudFront + OAC + 7 security headers + đường dẫn ngắn `/s`)*
- `alert_email = ""` *(tùy chọn — điền ở bước 5.4)*
- `google_client_id` / `google_client_secret` *(tùy chọn — điền ở bước 5.4)*

{{% notice info %}}
**Thiết kế tách vòng phụ thuộc CORS:** `aws_apigatewayv2_api` không khai báo `cors_configuration` và không làm origin của CloudFront. Lambda `vault-api` tự xử lý `OPTIONS /{proxy+}` và trả header `Access-Control-Allow-Origin` theo `FRONTEND_URL`, giúp CSP `connect-src` khóa chặt đúng domain.
{{% /notice %}}

## 2. Khởi tạo, kiểm tra & chạy Terraform

```powershell
terraform -chdir=infra init
terraform -chdir=infra fmt -check -recursive
terraform -chdir=infra validate
terraform -chdir=infra plan -out=tfplan
terraform -chdir=infra apply tfplan
Remove-Item infra\tfplan -ErrorAction SilentlyContinue
```

## 3. Lưu lại các Terraform Outputs

Ghi nhớ các giá trị đầu ra cho bước tiếp theo:
- `frontend_url` (ví dụ `https://d33xeyhfe7hgdr.cloudfront.net`)
- `cloudfront_distribution_id` (ví dụ `ERI1AL6LW71I5`)
- `api_base_url` (ví dụ `https://pgcxlul9gh.execute-api.ap-south-1.amazonaws.com`)
- `github_callback_url` (`<api_base_url>/auth/github/callback`)
- `cognito_domain_url` (`https://unoriginal-files-<ACCOUNT_ID>.auth.ap-south-1.amazoncognito.com`)

## 4. Xóa cache CloudFront sau khi cập nhật giao diện

```powershell
aws cloudfront create-invalidation `
  --distribution-id <CLOUDFRONT_DISTRIBUTION_ID> `
  --paths "/*" `
  --profile unoriginal-files
```
