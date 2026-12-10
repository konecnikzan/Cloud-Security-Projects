# 02 · M365 security audit sample (anonymized school audit)

## Problem
Schools hold children's personal data in Microsoft 365 but rarely have anyone reviewing its security. This is the anonymized output of a read-only audit of a school's Entra ID and Microsoft 365 tenant.

## What this does
- Read-only audit of Entra ID, Exchange Online, SharePoint/OneDrive, Teams and Intune
- Automated checks with Maester (CIS, CISA SCuBA) and Secure Score, plus manual log review
- Findings, severity, remediation and a 30/60/90-day plan

## Architecture
_TODO: add `docs/architecture.png` and embed it here._

<!-- ![Architecture](docs/architecture.png) -->

## Results
_TODO: before/after numbers and screenshots._

> **Data rule:** nothing in this folder may contain real names, tenant IDs, domains, user principal names or screenshots with personal data. Raw exports never enter this repo.

## Run it
This folder holds documents, not code. The methodology is in `methodology/`, the anonymized report in `report/`.

## As a client engagement
M365 / Entra security audit: 3-5 days, delivers an executive summary, findings table, remediation plan and a retest.

## Limitations
- Anonymized: names, tenant identifiers and screenshots with personal data are removed
- Published with the client's written permission
