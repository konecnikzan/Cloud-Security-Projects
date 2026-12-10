# 07 · AWS single-account security baseline

## Problem
Software companies start on AWS with one account, root keys in use and no logging. This project builds a single-account baseline and proves the improvement with Prowler.

## What this does
- Terraform: CloudTrail, AWS Config rules, IAM Access Analyzer, S3 Block Public Access, KMS
- GuardDuty and Security Hub during their trial periods
- EventBridge -> Lambda auto-remediation that re-blocks a public bucket
- Prowler scan before/after mapped to the CIS AWS benchmark

## Architecture
_TODO: add `docs/architecture.png` and embed it here._

<!-- ![Architecture](docs/architecture.png) -->

## Results
_TODO: before/after numbers and screenshots._

## Run it
_TODO: `terraform init/plan/apply` on a Free plan account. Do not create an AWS Organization (it ends Free plan credits)._

## As a client engagement
AWS posture review: 3-5 days, delivers Prowler findings, a prioritized remediation plan and baseline-as-code.

## Limitations
- Single account only; multi-account (Organizations, Control Tower) is out of scope on the Free plan
