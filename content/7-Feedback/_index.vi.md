---
title: "Phản hồi"
date: 2026-12-25
weight: 7
chapter: true
pre: "<b>7. </b>"
---

### Chương 7

# Phản hồi & Hướng phát triển

Một số ý tưởng cải tiến có thể thực hiện thêm sau workshop:

- Tích hợp quét mã độc tự động cho file tải lên S3 (ví dụ GuardDuty Malware Protection khi vùng và ngân sách hỗ trợ).
- Chuyển các thuộc tính cũ `hash_key`/`range_key` trong `infra/dynamodb.tf` sang cú pháp `key_schema` mới của AWS Provider v6.
- Bổ sung kiểm thử trình duyệt end-to-end (Playwright) cho luồng đăng nhập Cognito PKCE, Google và GitHub.
