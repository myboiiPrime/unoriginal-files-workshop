---
title: "Unoriginal Files — Workshop Kho Lưu Trữ Bảo Mật"
date: 2026-12-26
weight: 1
chapter: false
---

# Unoriginal Files — Workshop Kho Lưu Trữ File Bảo Mật

Chào mừng đến với trang báo cáo và hướng dẫn triển khai chi tiết Workshop **Unoriginal Files** — ứng dụng web **Kho lưu trữ & truyền file bảo mật 100% serverless ($0.00/giờ khi nhàn rỗi)** trên **AWS (`ap-south-1`, Mumbai)**.

{{% notice info %}}
**Ứng dụng trực tiếp (CloudFront HTTPS):** [https://d33xeyhfe7hgdr.cloudfront.net](https://d33xeyhfe7hgdr.cloudfront.net)
**Mã nguồn (GitHub):** [https://github.com/myboiiPrime/unoriginal-files](https://github.com/myboiiPrime/unoriginal-files)
**Tác giả / Liên hệ:** `ducanh0560@gmail.com` (`myboiiPrime`)
{{% /notice %}}

## 3 Trụ Cột Bảo Mật (3 Security Pillars)

| Trụ cột | Các biện pháp chính |
| :--- | :--- |
| **1. Phía người dùng (User-Side)** | CloudFront HTTPS (`301`) + **7 Security Headers** nghiêm ngặt (HSTS preload, CSP `default-src 'self'`, `DENY`, `nosniff`, `no-referrer`, `Permissions-Policy`, `COOP`) · Cognito PKCE (`Email/Password` + `Google`) · Lambda GitHub OAuth broker · **Presigned URL S3 giới hạn cứng 60s** · Link chia sẻ ngắn `/s#<16-ký-tự>` |
| **2. Phía máy chủ (Server-Side)** | API Gateway HTTP API v2 **Cognito JWT Authorizer** cho các route `/files*` · **IAM Role tối thiểu quyền riêng biệt** cho từng Lambda (không wildcard `*`) · **3 S3 bucket riêng tư** (BPA 4×true, OAC, `AES256`, chặn HTTP) · DynamoDB `PAY_PER_REQUEST` + **TTL & băm SHA-256** · **6 CloudWatch Alarms → Amazon SNS** gửi email cảnh báo |
| **3. Phía gói triển khai (Package-Side)** | 6 thư viện `@aws-sdk/*` ghim phiên bản chính xác (`3.1194.0`, `package-lock.json`, **0 lỗ hổng `npm audit`**) · Đóng gói ZIP tất định (deterministic) · **AWS Signer (`AWSLambda-SHA384-ECDSA`)** bắt buộc (`Enforce`) trên mọi Lambda |

## Mục lục báo cáo

| Mục | Nội dung |
| :--- | :--- |
| **[1. Worklog](/vi/1-worklog/)** | Nhật ký các cột mốc xây dựng và triển khai |
| **[2. Đề xuất dự án (Proposal)](/vi/2-proposal/)** | Problem Statement, Proposed Solution, End-to-End Workflow, AWS Services & Cost |
| **[3. Bài viết (Blogs Posted)](/vi/3-blogsposted/)** | Danh sách bài viết kỹ thuật |
| **[4. Sự kiện đã tham gia](/vi/4-eventparticipated/)** | Minh chứng tham gia sự kiện AWS |
| **[5. Workshop](/vi/5-workshop/)** | **Hướng dẫn triển khai từng bước từ đầu đến dọn dẹp tài nguyên** |
| **[6. Tự đánh giá](/vi/6-self-evaluation/)** | Bài học kỹ thuật và tự đánh giá |
| **[7. Phản hồi](/vi/7-feedback/)** | Góp ý và hướng phát triển tiếp theo |
| **[8. Tài liệu tham khảo](/vi/8-references/)** | Tài liệu chính thức AWS, Terraform và mã nguồn |
