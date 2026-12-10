# 05 · Secure Azure workload with policy guardrails

## Problem
Mid-sized companies move apps to Azure with public storage, secrets in config files and no guardrails. This project shows a small workload built secure by default, with policies that stop drift.

## What this does
- Bicep deployment: app with managed identity, Key Vault (RBAC), storage with public access disabled, private endpoints, logs to Log Analytics
- Azure Policy assignments and the ISO 27001 view in Defender for Cloud (free foundational CSPM)
- Checkov in CI fails the build on insecure infrastructure changes

## Architecture
_TODO: add `docs/architecture.png` and embed it here._

<!-- ![Architecture](docs/architecture.png) -->

## Results
_TODO: before/after numbers and screenshots._

## Run it
_TODO: `az deployment sub create ...`; delete the resource group after each session._

## As a client engagement
Azure security posture review: 3-5 days, delivers Secure Score before/after, policy recommendations and a prioritized fix list.

## Limitations
- Private endpoints cost a few euros per day; tear down after use
