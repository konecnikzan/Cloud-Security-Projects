# 01 · M365 security baseline as code

## Problem
A 40-person company pays for Microsoft 365 Business Premium but nobody has configured its security features. This project deploys a repeatable hardening baseline and proves it holds with continuous tests.

## What this does
- Deploys break-glass accounts, Conditional Access, authentication methods, Defender for Business and Intune baselines via Microsoft Graph PowerShell
- Runs Maester tests on a schedule and publishes an HTML report
- Maps every test to the NIS2 Article 21 / ZInfV-1 measure it evidences

## Architecture
_TODO: add `docs/architecture.png` and embed it here._

<!-- ![Architecture](docs/architecture.png) -->

## Results
_TODO: before/after numbers and screenshots._

## Run it
_TODO: prerequisites (PowerShell 7, Microsoft.Graph, Maester) and commands._

## As a client engagement
M365 hardening sprint: 3-5 days, delivers a configured tenant, a Maester report before/after and a short hardening report for management.

## Limitations
- Targets Business Premium (Entra ID P1); PIM and risk-based policies need P2
- Lab tenant only; review every policy before applying to production
