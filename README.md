# Cloud Security Projects

Microsoft 365, Azure and AWS security projects, built as a portfolio for cloud security
consulting for SMBs in Slovenia and the Alps-Adriatic region (NIS2 / ZInfV-1, ISO 27001).

Every project runs on free tiers or trials, is built as code, and ends with a
client-style deliverable.

| # | Project | Stack | Service it proves | Status |
| --- | --- | --- | --- | --- |
| 01 | [M365 security baseline as code](01-m365-baseline-as-code/) | PowerShell, Microsoft Graph, Maester | M365 / Entra hardening sprint | Planned |
| 02 | [M365 security audit sample (anonymized school audit)](02-m365-audit-sample/) | Maester, Secure Score | M365 / Entra security audit | Planned |
| 03 | [Sentinel detections as code](03-sentinel-detections-as-code/) | Sentinel, KQL, Bicep, Logic Apps | IR plan + 24/72 h reporting playbook | Planned |
| 04 | [NIS2 gap assistant (AI, local LLM)](04-nis2-gap-assistant/) | Python, Ollama, RAG | NIS2 / ZInfV-1 readiness assessment | Planned |
| 05 | [Secure Azure workload](05-azure-secure-workload/) | Bicep, Azure Policy, Defender for Cloud, Checkov | Azure security posture review | Planned |
| 06 | [CRA-ready Android pipeline](06-android-cra-pipeline/) | Gradle, CycloneDX, OSV-Scanner, MASVS | CRA product security | Planned |
| 07 | [AWS security baseline](07-aws-security-baseline/) | Terraform, GuardDuty, Security Hub, Prowler | AWS posture review | Planned |

Audit method and reusable templates (scope and authorization, finding format, severity
rating, evidence handling, report outline, risk register) live in
[`00-methodology/`](00-methodology/). Every engagement and project uses them.

## Repository conventions

- One folder per project, numbered in build order. Each has the same layout:
  `README.md`, `docs/`, code (`src/` or `infra/`), `tests/`, `examples/`.
- GitHub Actions workflows live in `.github/workflows/`, prefixed with the project number
  and filtered by path, so each project only runs its own CI.
- No client data, tenant IDs, user names or raw exports are ever committed. Real
  engagement data stays offline; only anonymized or synthetic samples go here.
- Cloud authentication from CI uses OIDC federated credentials, never stored secrets.
- Secret scanning runs on every push (gitleaks) and locally via pre-commit.

## Certifications
_TODO: add badges as they are earned (SC-300, ISO 27001 LI, SC-200, SC-500, AWS SCS)._

## Contact
[LinkedIn](https://www.linkedin.com/in/%C5%BEan-kone%C4%8Dnik-469b28a0/) / [konecnik.zan10@gmail.com](mailto:konecnik.zan10@gmail.com)
