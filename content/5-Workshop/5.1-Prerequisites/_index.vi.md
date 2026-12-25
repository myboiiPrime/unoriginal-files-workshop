---
title: "Chuẩn bị môi trường"
date: 2026-12-25
weight: 1
pre: "<b>5.1 </b>"
---

## 1. Công cụ cần thiết

Kiểm tra các công cụ sau đã được cài đặt trên máy:

```powershell
node -v             # >= 24.x
npm -v              # >= 11.x
git --version
terraform version   # >= 1.6 (đã kiểm thử với v1.17.3)
aws --version       # AWS CLI v2
```

## 2. Tải mã nguồn về máy

```powershell
git clone https://github.com/myboiiPrime/unoriginal-files.git
cd unoriginal-files
```

## 3. Cấu hình AWS Profile & Kiểm tra gói tài khoản (`ap-south-1`)

Đăng nhập profile `unoriginal-files` (vùng `ap-south-1`) và kiểm tra gói tài khoản có hỗ trợ **AWS Signer**:

```powershell
aws sts get-caller-identity --profile unoriginal-files --region ap-south-1
aws freetier get-account-plan-state --profile unoriginal-files --region ap-south-1
```

{{% notice note %}}
Với **New AWS Experience**, toàn bộ tài nguyên vùng (Regional) **bắt buộc** đặt tại `ap-south-1`. Kiến trúc này không dùng EC2, RDS, NAT Gateway, ALB, Lambda@Edge, StackSets hay tính năng đa vùng.
{{% /notice %}}
