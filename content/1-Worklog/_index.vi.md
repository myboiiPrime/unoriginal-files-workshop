---
title: "Nhật ký công việc (Worklog)"
date: 2026-12-25
weight: 1
chapter: true
pre: "<b>1. </b>"
---

### Chương 1

# Nhật ký công việc (Worklog)

Ghi nhận các cột mốc trong quá trình thiết kế, xây dựng, kiểm thử bảo mật và triển khai **Unoriginal Files**.

| Cột mốc | Công việc chính | Kết quả |
| :--- | :--- | :--- |
| **Kiến trúc & Đặc tả** | Thiết kế kiến trúc serverless 3 trụ cột (`ap-south-1`, `$0/giờ`), tách vòng phụ thuộc CORS CloudFront ⇄ API GW, lược đồ DynamoDB single-table và 13 route HTTP API v2. | Hoàn thành đặc tả & ADR. |
| **Hạ tầng Terraform** | Xây dựng Terraform mô-đun (`hashicorp/aws ~> 6.0`): 3 S3 bucket riêng tư, CloudFront + OAC + 7 security headers, Cognito, API GW JWT authorizer, IAM tối thiểu quyền, AWS Signer `Enforce`, CloudWatch & SNS. | `terraform fmt -check` & `validate` thành công. |
| **Backend & Đóng gói** | Viết Lambda Node.js 24 ESM (`vault-api`, `github-oauth`, fallback `frontend-serve`), ghim cứng `@aws-sdk/*` (`3.1194.0`), script đóng gói ZIP tất định và unit test offline. | **20/20** test PASS · **0** lỗ hổng `npm audit`. |
| **Frontend & Kiểm thử bảo mật** | Xây dựng giao diện Dark-First tuân thủ CSP nghiêm ngặt (không CDN, thanh tiến trình XHR `<progress>`, modal `<dialog>`, link chia sẻ `/s#<16-ký-tự>`) và bộ kiểm tra bảo mật tự động. | **19/19** kiểm tra bảo mật PASS. |
| **Triển khai AWS thực tế** | Deploy trên `ap-south-1`, chuyển sang CloudFront chính thức, bật GitHub OAuth (SSM) & Google Sign-In (Cognito IdP), xác nhận email cảnh báo SNS. | **8/8** smoke test PASS · **6/6** alarm `OK`. |
| **Tài liệu & Xuất bản** | Hoàn thiện đề xuất dự án, sơ đồ Draw.io XML, báo cáo Word/PDF, đẩy mã nguồn lên GitHub và xuất bản trang Hugo Learn trên GitHub Pages. | Đã hoạt động trực tuyến. |
