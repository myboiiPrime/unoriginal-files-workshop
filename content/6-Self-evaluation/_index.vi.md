---
title: "Tự đánh giá"
date: 2026-12-25
weight: 6
chapter: true
pre: "<b>6. </b>"
---

### Chương 6

# Tự đánh giá (Self-Evaluation)

## Các bài học kỹ thuật nổi bật

- **Phá vỡ vòng lặp phụ thuộc Terraform:** Xử lý CORS (`OPTIONS /{proxy+}`) và header origin chính xác bên trong Lambda `vault-api` thay vì trên API Gateway để loại bỏ vòng lặp CloudFront ⇄ API GW.
- **Phòng thủ theo chiều sâu trên 3 trụ cột:** Kết hợp đồng bộ CSP nghiêm ngặt, presigned URL 60s, băm SHA-256 token, IAM role tối thiểu quyền (không wildcard `*`), ghim cứng thư viện (`0` lỗ hổng `npm audit`) và AWS Signer (`Enforce`).
- **Tôn trọng rào chắn bảo mật AWS (SCP):** Phát hiện giới hạn đơn vùng `ap-south-1` chặn tạo chứng chỉ ACM/KMS ở `us-east-1`, xây dựng nhánh fallback `enable_cloudfront` để triển khai liên tục và ưu tiên giữ nguyên rào chắn bảo mật của dự án.

## Bảng tóm tắt

| Tiêu chí | Đánh giá | Ghi chú |
| :--- | :--- | :--- |
| Kiến trúc bảo mật | Tốt | Đầy đủ 3 trụ cột bảo mật và kiểm chứng thực tế |
| Infrastructure as Code | Tốt | Terraform mô-đun sạch sẽ (`v1.17.3`, `aws ~> 6.0`) |
| Kiểm thử & Tự động hóa | Tốt | 20/20 unit test, 19/19 security check, 8/8 live check |
| Tối ưu chi phí | Tốt | `$0.00/giờ` khi nhàn rỗi, vòng đời S3 8 ngày, DynamoDB TTL |
