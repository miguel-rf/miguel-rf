<div align="center">

# Miguel · `miguel-rf`

### DevSecOps · Cloud Security · Application & Supply Chain Security

[![Focus](https://img.shields.io/badge/Focus-DevSecOps%20%26%20Cloud%20Security-0A66C2?style=flat-square)](#flagship-ecosystem--aegispay)
[![Languages](https://img.shields.io/badge/Code-Go%20%7C%20Python%20%7C%20Terraform%20%7C%20SQL-00ADD8?style=flat-square)](#core-stack)
[![Cloud](https://img.shields.io/badge/Cloud-Azure%20%7C%20AWS%20%7C%20Kubernetes-2496ED?style=flat-square)](#core-stack)
[![Compliance](https://img.shields.io/badge/EU%20Compliance-DORA%20%7C%20CRA%20%7C%20RTS%202024%2F1774-2EA043?style=flat-square)](https://github.com/miguel-rf/aegispay-devsecops-hub/blob/main/docs/adr/ADR-001-regulatory-scope-dora-cra-nis2-ens.md)

Building **fail-closed security pipelines**, **least-privilege cloud infrastructure**, and **verifiable software supply chains** — backed by reproducible tests and measurable CI evidence rather than unverified claims.

</div>

---

## Flagship Ecosystem · AegisPay

[**AegisPay**](https://github.com/miguel-rf/aegispay-devsecops-hub) is a multi-repository DevSecOps engineering lab modeling an EU-regulated B2B payments platform (**DORA / RTS 2024/1774**) with a commercial merchant CLI/SDK (**EU Cyber Resilience Act**). Every security control is backed by automated tests, threat modeling (**STRIDE**), and formal Architecture Decision Records (**ADRs**).

```mermaid
flowchart LR
    HUB["0. aegispay-devsecops-hub\nSTRIDE · ADRs · Verified Evidence"]
    API["1. aegispay-api (Go + PG17)\nACID Ledger · RLS · Anti-BOLA\nDistroless · Betterleaks v2"]
    PIPE["2. aegispay-golden-pipelines\nSHA-Pinned CI · SAST · Trivy · Attest"]
    AZ["3. aegispay-cloud-azure\nTerraform · OIDC · Azure Policy · Python"]
    K8S["4. aegispay-k8s-platform\nArgoCD · Kyverno · Vault · Falco"]
    ENG["5. aegispay-sec-engine (Go)\nASPM Gate · OSV/KEV/EPSS · DORA/CRA"]

    HUB -.->|Governance & Threat Model| API
    API -->|Reusable Pipelines| PIPE
    PIPE -->|Policy Gate| ENG
    PIPE -->|Signed Image + GitOps PR| K8S
    AZ -->|OIDC · Key Vault · AKS| K8S
    K8S -->|Runtime & Cron Watch| ENG
```

| # | Repository | Stack & Controls | Status |
| :-: | :--- | :--- | :---: |
| **0** | [**`aegispay-devsecops-hub`**](https://github.com/miguel-rf/aegispay-devsecops-hub) | Architecture Blueprint, [STRIDE Threat Model](https://github.com/miguel-rf/aegispay-devsecops-hub/blob/main/docs/threat-model/STRIDE.md), [DORA/CRA/NIS2/ENS ADR](https://github.com/miguel-rf/aegispay-devsecops-hub/blob/main/docs/adr/ADR-001-regulatory-scope-dora-cra-nis2-ens.md) & Verified Evidence Board | 🟢 Active |
| **1** | [**`aegispay-api`**](https://github.com/miguel-rf/aegispay-api) | **Go 1.27** + **PostgreSQL 17**: Double-entry ACID ledger, idempotency (`exit 3` CLI), composite tenant FKs, RLS & column-level grants (`aegispay_app`), per-merchant rate limiting, `govulncheck`, Betterleaks v2, `distroless/static-debian13:nonroot`, protected `main` (`enforce_admins=true`) | 🟢 Verified in CI |
| **2** | `aegispay-golden-pipelines` | Reusable GitHub Actions workflows, `harden-runner`, Semgrep, Trivy JSON, Cosign & `actions/attest` | 🗺️ Next up |
| **3** | `aegispay-cloud-azure` | Terraform/OpenTofu, Entra ID OIDC, Azure Policy `Deny`, Python Event Grid auto-remediation | 🗺️ Planned |
| **4** | `aegispay-k8s-platform` | ArgoCD GitOps, Kyverno 1.20 `ImageValidatingPolicy`, Vault Injector, Falco eBPF, DR RTO/RPO | 🗺️ Planned |
| **5** | `aegispay-sec-engine` | Custom Go ASPM engine (`gate`, `watch`, `assess`, `report`) with reachability & DORA/CRA drafts | 🗺️ Next up |

---

## Cloud Security, Backup & Cryptography Projects

| Project | Stack | Security Highlights |
| :--- | :--- | :--- |
| [**`hardened-backup-agent`**](https://github.com/miguel-rf/hardened-backup-agent) | **Python 3.12**, `cryptography`, `boto3` | Client-side **AES-256-GCM** (`HBA2` + AAD binding), atomic `0600` keygen (no overwrite), **anti-Tar-Slip (`CWE-22`)** extraction with `filter="data"`, SHA-256 verification, S3 pagination & KMS support. Verified in CI with `ruff`, `mypy --strict`, **Bandit SAST**, and `pytest`. |
| [**`secure-cloud-vault`**](https://github.com/miguel-rf/secure-cloud-vault) | **Terraform**, **AWS** (S3, KMS, IAM) | Ransomware-resistant AWS backup vault companion: **S3 Object Lock** (WORM), Customer-Managed **KMS CMK** with rotation, TLS-only & KMS-only bucket policies, dedicated access-log bucket, and **split write-only / read-only IAM roles** (zero static access keys in state). Verified in CI with `terraform validate` & **Trivy IaC**. |
| [**`xaes`**](https://github.com/miguel-rf/xaes) | **Python** | CLI utility implementing OpenSSL `enc`-compatible AES-128-CBC encryption and decryption. |

> *Other engineering work:* [**`Kiroku`**](https://github.com/miguel-rf/Kiroku) — Android app built with Kotlin, Jetpack Compose, and Material 3.

---

## Core Stack

| Domain | Technologies & Practices |
| :--- | :--- |
| **Languages** | Go, Python, SQL (PostgreSQL), HCL (Terraform), Bash |
| **CI/CD & Supply Chain** | GitHub Actions (SHA-pinned, least-privilege tokens), Dependabot, `govulncheck`, Betterleaks v2, Bandit, Trivy |
| **Cloud & IaC** | Microsoft Azure, AWS (S3, KMS, IAM, STS), Terraform, Docker (`distroless`, rootless, read-only FS) |
| **AppSec & Data Security** | STRIDE Threat Modeling, OWASP API Top 10 (Anti-BOLA, Fairness/DoS), PostgreSQL RLS & Least-Privilege Roles, AES-256-GCM |
| **Governance & EU Frameworks** | DORA & RTS 2024/1774, EU Cyber Resilience Act (CRA), NIS2, ENS (reference), Private Vulnerability Reporting (CVD) |

---

## Security Engineering Principles

* **Fail-Closed by Default:** Broken scanner configs, invalid JWTs, missing signatures, or unverified archives block execution instead of degrading silently.
* **Defense in Depth & Least Privilege:** Application checks are reinforced at the database layer (composite FKs, column-level grants, RLS) and IAM layer (split write-only / read-only roles, zero static credentials).
* **Measurable Evidence Over Claims:** Every control documented in my repositories links directly to reproducible tests and passing CI runs.
