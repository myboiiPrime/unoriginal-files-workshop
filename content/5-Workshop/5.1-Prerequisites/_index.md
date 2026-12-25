---
title: "Prerequisites"
date: 2026-12-25
weight: 1
pre: "<b>5.1 </b>"
---

## 1. Local Tools Required

Verify the following tools are installed and on your `PATH`:

```powershell
node -v        # >= 24.x
npm -v         # >= 11.x
git --version
terraform version   # >= 1.6 (tested with v1.17.3)
aws --version       # AWS CLI v2
```

## 2. Clone the Repository

```powershell
git clone https://github.com/myboiiPrime/unoriginal-files.git
cd unoriginal-files
```

## 3. Configure AWS Profile & Verify Plan (`ap-south-1`)

Sign in to your AWS profile (`unoriginal-files` targeting `ap-south-1`) and verify your project plan supports **AWS Signer**:

```powershell
aws sts get-caller-identity --profile unoriginal-files --region ap-south-1
aws freetier get-account-plan-state --profile unoriginal-files --region ap-south-1
```

{{% notice note %}}
On the **New AWS Experience**, all Regional resources **must** be created in your project's assigned Region (`ap-south-1`). Multi-Region replication, StackSets, Lambda@Edge, and paid hourly resources (EC2, RDS, NAT Gateway, ALB) are excluded from this architecture.
{{% /notice %}}
