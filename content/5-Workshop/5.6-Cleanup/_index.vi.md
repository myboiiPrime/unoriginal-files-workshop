---
title: "Dọn dẹp tài nguyên"
date: 2026-12-26
weight: 6
pre: "<b>5.6 </b>"
---

Sau khi hoàn thành workshop, hãy làm trống cả 3 S3 bucket (bao gồm object version và delete marker trong bucket `artifacts` có bật versioning) rồi chạy `terraform destroy`.

{{% notice warning %}}
Trên Windows PowerShell 5.1, `Set-Content -Encoding utf8` tạo ký tự BOM gây lỗi `aws s3api delete-objects --delete file://...`. Script dưới đây ghi file JSON UTF-8 không BOM và tự bỏ qua nếu không có object version nào.
{{% /notice %}}

```powershell
# 1. Xóa toàn bộ object hiện tại trong 3 bucket
aws s3 rm "s3://<VAULT_BUCKET>" --recursive --profile unoriginal-files --region ap-south-1
aws s3 rm "s3://<FRONTEND_BUCKET>" --recursive --profile unoriginal-files --region ap-south-1
aws s3 rm "s3://<ARTIFACTS_BUCKET>" --recursive --profile unoriginal-files --region ap-south-1

# 2. Xóa các version & delete marker còn lại trong bucket artifacts
$versions = (aws s3api list-object-versions --bucket "<ARTIFACTS_BUCKET>" --profile unoriginal-files --region ap-south-1 --output json --query "{Objects: Versions[].{Key:Key,VersionId:VersionId}}") -join "`n"
if ($versions -and ($versions | ConvertFrom-Json).Objects) {
  [System.IO.File]::WriteAllText("$PWD\versions.json", $versions, (New-Object System.Text.UTF8Encoding $false))
  aws s3api delete-objects --bucket "<ARTIFACTS_BUCKET>" --delete file://versions.json --profile unoriginal-files --region ap-south-1
}

$markers = (aws s3api list-object-versions --bucket "<ARTIFACTS_BUCKET>" --profile unoriginal-files --region ap-south-1 --output json --query "{Objects: DeleteMarkers[].{Key:Key,VersionId:VersionId}}") -join "`n"
if ($markers -and ($markers | ConvertFrom-Json).Objects) {
  [System.IO.File]::WriteAllText("$PWD\markers.json", $markers, (New-Object System.Text.UTF8Encoding $false))
  aws s3api delete-objects --bucket "<ARTIFACTS_BUCKET>" --delete file://markers.json --profile unoriginal-files --region ap-south-1
}

Remove-Item versions.json, markers.json -ErrorAction SilentlyContinue

# 3. Hủy toàn bộ hạ tầng AWS bằng Terraform
terraform -chdir=infra destroy
```
