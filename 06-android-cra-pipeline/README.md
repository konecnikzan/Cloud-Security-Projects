# 06 · CRA-ready Android release pipeline

## Problem
From 11 September 2026, manufacturers must report actively exploited vulnerabilities within 24 hours under the EU Cyber Resilience Act; full requirements apply from 11 December 2027. Most product teams have no SBOM or vulnerability process yet.

## What this does
- CI pipeline that builds the app, generates a CycloneDX SBOM and scans dependencies with OSV-Scanner
- Secret scanning and a MASVS-L1 checklist
- Vulnerability disclosure policy, security.txt and a 24 h CRA reporting runbook

## Architecture
_TODO: add `docs/architecture.png` and embed it here._

<!-- ![Architecture](docs/architecture.png) -->

## Results
_TODO: before/after numbers and screenshots._

## Run it
_TODO: point the pipeline at the sample app and run the workflow._

## As a client engagement
CRA readiness for product teams: SBOM, vulnerability handling process and reporting runbook, 4-8 days.

## Limitations
- Demonstrated on a sample app; CE marking and conformity assessment are out of scope
