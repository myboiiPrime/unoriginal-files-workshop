---
title: "Backend & Bảo mật gói triển khai"
date: 2026-12-26
weight: 2
pre: "<b>5.2 </b>"
---

Bước này áp dụng **Trụ cột 3 — Package-Side Security** trước khi Terraform tải lên và ký số mã nguồn Lambda.

## 1. Ghim cứng thư viện tối thiểu

`backend/package.json` sử dụng `"type": "module"`, không có `devDependencies`, bật `save-exact=true` và **chỉ dùng 6 gói AWS SDK v3** ghim chính xác `3.1194.0`:

- `@aws-sdk/client-cognito-identity-provider`
- `@aws-sdk/client-dynamodb`
- `@aws-sdk/client-s3`
- `@aws-sdk/client-ssm`
- `@aws-sdk/lib-dynamodb`
- `@aws-sdk/s3-request-presigner`

## 2. Cài đặt, Kiểm tra lỗ hổng, Unit Test & Đóng gói tất định

```powershell
cd backend
npm ci --ignore-scripts
npm audit --audit-level=moderate
npm test
npm run package
cd ..
```

Kết quả mong đợi:
- `npm audit --audit-level=moderate` → **`found 0 vulnerabilities`** (`38` gói)
- `npm test` → **`20 passed, 0 failed`** (3 bộ test offline qua dependency injection: `vault-api`, `github-oauth`, `frontend-serve`)
- `npm run package` → tạo 3 file ZIP chuẩn dấu `/` trong `backend/dist/`:
  - `vault-api.zip`
  - `github-oauth.zip`
  - `frontend-serve.zip`

{{% notice tip %}}
Chạy `npm run package` nhiều lần luôn cho ra **cùng một mã băm SHA-256** vì `scripts/package.mjs` sắp xếp tên file, chuẩn hóa dấu `/` và cố định mốc thời gian DOS (tránh lỗi đường dẫn Windows của `Compress-Archive`).
{{% /notice %}}
