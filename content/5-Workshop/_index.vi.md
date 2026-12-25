---
title: "Workshop"
date: 2026-12-26
weight: 5
chapter: true
pre: "<b>5. </b>"
---

### Chương 5

# Workshop — Hướng dẫn triển khai Kho Lưu Trữ Bảo Mật

Làm theo từng bước dưới đây để triển khai, cấu hình, kiểm thử và dọn dẹp **Unoriginal Files** trên vùng **`ap-south-1` (Mumbai)** với chi phí **$0.00/giờ khi nhàn rỗi** và đầy đủ **3 Trụ Cột Bảo Mật**.

![Sơ đồ kiến trúc Unoriginal Files](/images/architecture-diagram.jpg)

## Các phần của Workshop

1. **[5.1 Chuẩn bị môi trường](/vi/5-workshop/5.1-prerequisites/)** — Kiểm tra công cụ cục bộ, gói tài khoản AWS / AWS Signer và clone mã nguồn.
2. **[5.2 Backend & Bảo mật gói triển khai](/vi/5-workshop/5.2-backend-and-packaging/)** — Ghim phiên bản `@aws-sdk/*`, `npm audit`, chạy unit test và đóng gói ZIP tất định.
3. **[5.3 Triển khai hạ tầng Terraform](/vi/5-workshop/5.3-infrastructure-deploy/)** — Tạo hạ tầng `S3`, `CloudFront OAC`, `Cognito`, `API GW JWT`, `IAM`, `AWS Signer`, `CloudWatch/SNS`.
4. **[5.4 Cấu hình OAuth & Cảnh báo SNS](/vi/5-workshop/5.4-oauth-and-alerts/)** — Kết nối GitHub OAuth (SSM), Google Sign-In (Cognito IdP) và email cảnh báo SNS.
5. **[5.5 Kiểm thử & Xác minh bảo mật](/vi/5-workshop/5.5-verification-and-testing/)** — Chạy script kiểm tra tự động và smoke test trực tiếp trên CloudFront, `/s#<16-ký-tự>`, OAuth và SNS.
6. **[5.6 Dọn dẹp tài nguyên](/vi/5-workshop/5.6-cleanup/)** — Xóa an toàn 3 S3 bucket (bao gồm object versioned) và chạy `terraform destroy`.

{{% notice info %}}
**Mã nguồn:** [https://github.com/myboiiPrime/unoriginal-files](https://github.com/myboiiPrime/unoriginal-files)
**Bản triển khai thực tế:** [https://d33xeyhfe7hgdr.cloudfront.net](https://d33xeyhfe7hgdr.cloudfront.net)
{{% /notice %}}
