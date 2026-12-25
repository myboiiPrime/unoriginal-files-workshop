---
title: "Đề xuất dự án (Proposal)"
date: 2026-12-25
weight: 2
chapter: true
pre: "<b>2. </b>"
---

### Chương 2

# Đề xuất dự án — Unoriginal Files

## Thông tin dự án

| Trường | Giá trị |
| :--- | :--- |
| **Tên dự án** | Unoriginal Files — Kho lưu trữ & truyền file bảo mật serverless |
| **Vùng AWS (Region)** | `ap-south-1` (Mumbai) |
| **AWS Account ID** | `<ACCOUNT_ID>` *(đã che khi chia sẻ công khai)* |
| **Mã nguồn (GitHub)** | [https://github.com/myboiiPrime/unoriginal-files](https://github.com/myboiiPrime/unoriginal-files) |
| **Ứng dụng trực tiếp** | [https://d33xeyhfe7hgdr.cloudfront.net](https://d33xeyhfe7hgdr.cloudfront.net) |
| **Chi phí nhàn rỗi** | **$0.00 / giờ** (100% serverless) |
| **Tác giả / Liên hệ** | `ducanh0560@gmail.com` (`myboiiPrime`) |

---

## 1. Problem Statement (Bài toán)

Các nhóm nhỏ và sinh viên thường cần lưu trữ, chia sẻ file nhạy cảm nhưng không muốn duy trì máy chủ tốn kém. Các cách làm tạm bợ thường gặp 4 vấn đề lớn:

1. **Rủi ro phía người dùng:** Dùng HTTP thuần, thiếu CSP/HSTS chống XSS/clickjacking, để lộ token trong lịch sử trình duyệt hoặc header `Referer`.
2. **Rủi ro phía máy chủ:** S3 bucket public, IAM cấp quyền quá rộng (`*`), link tải tồn tại quá lâu hoặc API không xác thực.
3. **Rủi ro phía gói triển khai:** Thư viện npm không ghim phiên bản, lỗ hổng CVE phụ thuộc, gói ZIP không tái lập được và Lambda không ký số.
4. **Chi phí nhàn rỗi cao:** Kiến trúc EC2/RDS/NAT Gateway/ALB tốn tiền theo giờ ngay cả khi không có người dùng.

---

## 2. Proposed Solution (Giải pháp đề xuất)

**Unoriginal Files** là hệ thống **Secure File Vault 100% serverless ($0.00/giờ khi nhàn rỗi)** trên **`ap-south-1`**, xây dựng bằng **Terraform (`>= 1.6`, `hashicorp/aws ~> 6.0`)**, **AWS Lambda Node.js 24 ESM (ARM64)** và **giao diện web tĩnh Dark-First tuân thủ CSP nghiêm ngặt**.

![Kiến trúc hệ thống Unoriginal Files](/images/architecture-diagram.jpg)

- **Trụ cột 1 — User-Side:** CloudFront HTTPS (`301`) + 7 security headers (HSTS preload, CSP `default-src 'self'`, `DENY`, `nosniff`, `no-referrer`, `Permissions-Policy`, `COOP`), Cognito PKCE (`Email/Password` + `Google`), Lambda GitHub OAuth broker (`__Host-gh_state` + mã dùng một lần 60s), presigned URL S3 giới hạn cứng 60s và link chia sẻ `/s#<16-ký-tự>`.
- **Trụ cột 2 — Server-Side:** API Gateway HTTP API v2 Cognito JWT Authorizer cho `/files*`, IAM role tối thiểu quyền riêng biệt (không wildcard `*`), 3 S3 bucket riêng tư (BPA 4×true, OAC, `AES256`, chặn HTTP), DynamoDB `PAY_PER_REQUEST` + TTL + băm SHA-256 và 6 CloudWatch Alarms → Amazon SNS.
- **Trụ cột 3 — Package-Side:** 6 gói `@aws-sdk/*` ghim chính xác `3.1194.0` (`package-lock.json`, `0` lỗ hổng `npm audit`), đóng gói ZIP tất định và **AWS Signer (`AWSLambda-SHA384-ECDSA`)** bắt buộc (`Enforce`) trên mọi Lambda.

---

## 3. End-to-End Workflow (Luồng hoạt động)

1. **Phân phối giao diện (OAC):** Người dùng truy cập CloudFront HTTPS → OAC SigV4 đọc S3 frontend riêng tư (truy cập thẳng S3 bị `403`) và gắn đủ 7 security headers.
2. **Đăng nhập Cognito PKCE & Google:** SPA tạo PKCE `S256` gọi Cognito Hosted UI (`identity_provider=Google` cho Google), xóa ngay query trên `/callback.html` bằng `history.replaceState` và chỉ lưu token trong `sessionStorage` (không lưu refresh token).
3. **GitHub OAuth Broker:** `GET /auth/github/start` đặt cookie `__Host-gh_state` và lưu state băm SHA-256 vào DynamoDB; callback kiểm tra state + email đã xác minh + `custom:github_id` chống chiếm tài khoản rồi cấp mã dùng 1 lần 60s `#github_code=`.
4. **Tải file lên trực tiếp S3 (60s):** `POST /files/upload-url` cấp URL `PutObject` 60s (`PENDING`, TTL 1 giờ) → trình duyệt upload thẳng lên S3 bằng XHR `<progress>` (gỡ header `Authorization`) → `POST /files/{fileId}/complete` kiểm tra kích thước bằng `HeadObject` và chuyển sang `ACTIVE` (TTL 7 ngày).
5. **Tải xuống, xóa & chia sẻ `/s#<16-ký-tự>`:** Tải xuống trả URL `attachment` 60s. Xóa dữ liệu dọn cả S3 và share qua `GSI1`. Link chia sẻ giữ token 96-bit sau dấu `#` để không rò rỉ vào log/Referer và đếm lượt tải nguyên tử (`410 gone` khi hết lượt/hết hạn).

---

## 4. Trách nhiệm các dịch vụ AWS

| Dịch vụ | Tài nguyên | Vai trò chính |
| :--- | :--- | :--- |
| **Amazon CloudFront** | `ERI1AL6LW71I5` | CDN HTTPS toàn cầu, OAC SigV4, 7 security headers |
| **Amazon S3 (×3)** | `unoriginal-files-{frontend,vault,artifacts}-<ACCOUNT_ID>` | Giao diện tĩnh + `/s`, file người dùng mã hóa (xóa sau 8 ngày), ZIP Lambda có versioning |
| **Amazon Cognito** | `ap-south-1_48i23mmz0` | Email/Password PKCE, Google IdP, client broker GitHub, cấp JWT |
| **API Gateway HTTP API v2** | `pgcxlul9gh` (13 route) | JWT authorizer cho `/files*`, throttle (50/25), JSON access log |
| **AWS Lambda (×2)** | `vault-api`, `github-oauth` | `nodejs24.x`, `arm64`, 256 MB, ký số & quyền tối thiểu |
| **Amazon DynamoDB** | `unoriginal-files-vault` | `PAY_PER_REQUEST`, PITR, SSE, TTL `expiresAt`, `GSI1`, băm SHA-256 |
| **AWS IAM** | 2 role riêng biệt | Trust `aws:SourceAccount`, không wildcard `*` |
| **AWS Signer** | `unoriginal_files_lambda` | `AWSLambda-SHA384-ECDSA`, chế độ `Enforce` |
| **SSM Parameter Store** | `/unoriginal-files/github/*` | Lưu GitHub `client_id` (`String`) & `client_secret` (`SecureString`) |
| **CloudWatch & SNS** | 6 alarm → `unoriginal-files-security-alerts` | Log ẩn secret 14 ngày, cảnh báo email 4xx/5xx/error/throttle |

---

## 5. Ước tính chi phí (`ap-south-1`)

**Chi phí nhàn rỗi:** **$0.00 / giờ** (so với `$75–$120+/tháng` khi chạy EC2 + RDS + NAT Gateway + ALB liên tục).

| Dịch vụ | Hạn mức Free Tier | Ước tính Workshop / tháng |
| :--- | :--- | :---: |
| CloudFront | 1 TB out + 10M request/tháng | **$0.00** |
| S3 (×3) | 5 GB, 20k GET, 2k PUT (tự xóa sau 8 ngày) | **$0.00 – $0.02** |
| Cognito | 10,000 MAU/tháng | **$0.00** |
| API Gateway HTTP API v2 | 1M request/tháng | **$0.00 – $0.06** |
| Lambda (ARM64) | 1M request + 400k GB-s/tháng | **$0.00** |
| DynamoDB (on-demand) | 25 GB lưu trữ | **$0.00 – $0.10** |
| AWS Signer & SSM Standard | Miễn phí | **$0.00** |
| CloudWatch & SNS Email | 5 GB log, 10 alarm, 1,000 email/tháng | **$0.00** |
| **Tổng cộng** | **100% Serverless** | **~$0.00 – $0.18 / tháng** |
