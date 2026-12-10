# 03 · Sentinel detections as code

## Problem
Under NIS2 / ZInfV-1 a company must send an early warning within 24 hours of a significant incident. Most SMBs have neither detection nor a plan. This project builds both.

## What this does
- Deploys a Sentinel workspace with Bicep and connects Entra ID and Defender XDR
- Six KQL analytics rules mapped to MITRE ATT&CK, deployed from Git
- A Logic App playbook that disables a user and revokes sessions
- An incident response plan and a 24 h / 72 h reporting playbook for URSIV / SI-CERT

## Architecture
_TODO: add `docs/architecture.png` and embed it here._

<!-- ![Architecture](docs/architecture.png) -->

## Results
_TODO: before/after numbers and screenshots._

## Run it
_TODO: lab prerequisites (E5 trial + Sentinel trial) and deploy commands._

## As a client engagement
IR readiness package: detection review, IR plan, reporting playbook and a tabletop exercise, 4-6 days.

## Limitations
- Built on 31-day trials; costs apply after the trial
- Detections tuned for a small lab tenant
