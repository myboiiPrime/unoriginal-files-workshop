---
title: "Resource Cleanup"
date: 2026-12-25
weight: 6
pre: "<b>5.6 </b>"
---

When you finish testing the workshop, empty all 3 S3 buckets (including object versions and delete markers in the **versioned** `artifacts` bucket) and destroy the Terraform stack so zero resources remain.

{{% notice warning %}}
On Windows PowerShell 5.1, `Set-Content -Encoding utf8` writes a BOM that breaks `aws s3api delete-objects --delete file://...`. The script below writes BOM-free UTF-8 JSON and safely skips empty results.
{{% /notice %}}

```powershell
# 1. Empty current objects in all 3 buckets
aws s3 rm "s3://<VAULT_BUCKET>" --recursive --profile unoriginal-files --region ap-south-1
aws s3 rm "s3://<FRONTEND_BUCKET>" --recursive --profile unoriginal-files --region ap-south-1
aws s3 rm "s3://<ARTIFACTS_BUCKET>" --recursive --profile unoriginal-files --region ap-south-1

# 2. Remove remaining versions & delete markers in the versioned artifacts bucket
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

# 3. Destroy all AWS resources via Terraform
terraform -chdir=infra destroy
```
