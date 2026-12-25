---
title: "Kiểm thử & Xác minh bảo mật"
date: 2026-12-25
weight: 5
pre: "<b>5.5 </b>"
---

## 1. Kiểm thử tự động (Unit & Security Verifier)

Chạy tại thư mục gốc của repository:

```powershell
npm test --prefix backend
node security-qa/verify-security.mjs
```

Kết quả mong đợi:
- `npm test --prefix backend` → **20/20 PASS** (3 bộ test)
- `node security-qa/verify-security.mjs` → **19/19 PASS** (không có tài nguyên tính phí theo giờ, chỉ `ap-south-1`, IAM không wildcard, CloudFront OAC + 7 headers, CSP nghiêm ngặt, ZIP tất định, AWS Signer `Enforce`)

## 2. Kiểm tra trực tiếp HTTPS, OAC & API

| Hạng mục | Mong đợi | Kết quả |
| :--- | :--- | :--- |
| `http://<cloudfront>/` | `301` → `https://` | **PASS** |
| `https://<cloudfront>/` | `200` + đủ 7 security headers | **PASS** |
| `https://<cloudfront>/s` | `200` `text/html` (`/js/share.js` + 7 headers) | **PASS** |
| `https://<cloudfront>/config.js` | `200`, `googleEnabled: true`, `githubEnabled: true` | **PASS** |
| Truy cập thẳng S3 frontend | `403 AccessDenied` (bắt buộc qua OAC) | **PASS** |
| `GET /health` | `200 {"status":"ok"}` + đúng CORS origin | **PASS** |
| `OPTIONS /files` | `204` preflight CORS khớp domain | **PASS** |
| `GET /files` (không JWT) | `401 Unauthorized` | **PASS** |
| `GET /auth/github/start` | `302` GitHub OAuth + cookie `__Host-gh_state` | **PASS** |

## 3. Kiểm tra luồng End-to-End trên trình duyệt

1. Mở [https://d33xeyhfe7hgdr.cloudfront.net](https://d33xeyhfe7hgdr.cloudfront.net) và đăng nhập bằng **Email/Password**, **Google**, hoặc **GitHub**.
2. Kéo thả một file → theo dõi thanh tiến trình XHR `<progress>` lên `100%` → xác nhận file hiện trong danh sách.
3. Nhấn **Share** (`maxDownloads = 1`) → sao chép link ngắn `/s#<16-ký-tự>` → mở bằng tab ẩn danh:
   - Lượt tải thứ 1 → thành công (`200`, `attachment`).
   - Lượt tải thứ 2 → bị chặn (`410 gone`).
4. Nhấn **Delete** → file bị xóa khỏi S3 và DynamoDB, link chia sẻ trả `404`.

## 4. Giám sát: Log, Metric & Alert

Kiểm tra đầy đủ cả 3 thành phần đo lường (**Log**, **Metric**, **Alert**) bằng AWS CLI (`ap-south-1`):

### Log (Lưu giữ 14 ngày, JSON tự động ẩn secret)

```powershell
# Log thực thi Lambda (token, secret, cookie, presigned URL được tự động che)
aws logs tail /aws/lambda/unoriginal-files-vault-api --since 15m --profile unoriginal-files --region ap-south-1
aws logs tail /aws/lambda/unoriginal-files-github-oauth --since 15m --profile unoriginal-files --region ap-south-1

# JSON access log của API Gateway HTTP API v2
aws logs tail /aws/apigateway/unoriginal-files-api --since 15m --profile unoriginal-files --region ap-south-1
```

### Metric (API Gateway & Lambda)

```powershell
$start = (Get-Date).ToUniversalTime().AddHours(-1).ToString("yyyy-MM-ddTHH:mm:ssZ")
$end   = (Get-Date).ToUniversalTime().ToString("yyyy-MM-ddTHH:mm:ssZ")

# Số lượng request API Gateway (Count, 4xx, 5xx)
aws cloudwatch get-metric-statistics --namespace AWS/ApiGateway --metric-name Count `
  --dimensions Name=ApiId,Value=pgcxlul9gh Name=Stage,Value='$default' `
  --start-time $start --end-time $end --period 300 --statistics Sum `
  --profile unoriginal-files --region ap-south-1

# Chỉ số lỗi (Errors), thời gian chạy (Duration) và lượt gọi của Lambda
aws cloudwatch get-metric-statistics --namespace AWS/Lambda --metric-name Errors `
  --dimensions Name=FunctionName,Value=unoriginal-files-vault-api `
  --start-time $start --end-time $end --period 300 --statistics Sum `
  --profile unoriginal-files --region ap-south-1
```

### Alert (6 CloudWatch Alarms → Amazon SNS)

```powershell
aws cloudwatch describe-alarms --alarm-name-prefix "unoriginal-files-" `
  --query "MetricAlarms[].{Name:AlarmName,State:StateValue,Metric:MetricName,Threshold:Threshold}" `
  --output table --profile unoriginal-files --region ap-south-1
```

Cả 6 cảnh báo (`api-4xx-spike`, `api-5xx`, `vault-api-errors`, `vault-api-throttles`, `github-oauth-errors`, `github-oauth-throttles`) đều ở trạng thái **`OK`** và gửi thông báo tới SNS topic `unoriginal-files-security-alerts` (xem ảnh minh chứng email đã che thông tin nhạy cảm tại [5.4 Cấu hình OAuth & Cảnh báo SNS](/vi/5-workshop/5.4-oauth-and-alerts/)).
