<a href="https://github.com/miguel-rf/aegispay-api/blob/ed06031f4d88d79e0679b84e5337070fb1dd7868/scripts/git-hooks/pre-commit#L31-L39">
  <picture>
    <source media="(min-width: 601px) and (prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-mobile-dark.svg">
    <source media="(max-width: 600px)" srcset="assets/banner-mobile-light.svg">
    <img src="assets/banner-light.svg" alt="I build pipelines that fail closed. A pipe runs from commit to release through three valves: tests, vulnerabilities and secrets. The config of the secrets scan is broken, so its valve stays shut and nothing reaches the release.">
  </picture>
</a>

I'm Miguel. I work on DevSecOps and cloud security, mostly in Go, Python and Terraform. I design for the day a control breaks: the scanner that can't start, the API check someone forgot, the stolen backup credential. Each drawing on this page links to the code or test behind it.

## AegisPay

A fictional payment company in Spain that I'm building as a security lab, with synthetic data. I use it to work out what DORA and the Cyber Resilience Act mean for real code.

<a href="https://github.com/miguel-rf/aegispay-api/blob/ed06031f4d88d79e0679b84e5337070fb1dd7868/internal/ledger/postgres_integration_test.go#L149-L180">
  <picture>
    <source media="(min-width: 601px) and (prefers-color-scheme: light)" srcset="assets/aegispay-light.svg">
    <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/aegispay-dark.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/aegispay-mobile-dark.svg">
    <source media="(max-width: 600px)" srcset="assets/aegispay-mobile-light.svg">
    <img src="assets/aegispay-light.svg" alt="A payment from someone else's account meets two valves in a row. If the API check ever fails, PostgreSQL still refuses, and nothing reaches the ledger.">
  </picture>
</a>

- [**aegispay-api**](https://github.com/miguel-rf/aegispay-api) [![CI status of aegispay-api](https://img.shields.io/github/actions/workflow/status/miguel-rf/aegispay-api/ci.yml?branch=main&label=CI&style=flat-square)](https://github.com/miguel-rf/aegispay-api/actions/workflows/ci.yml)<br>
  Payments API, command-line client and SDK in Go, on PostgreSQL 17 with a double-entry ledger. A retried payment is charged once, and the API's own database role can't edit or delete a payment.
- [**aegispay-devsecops-hub**](https://github.com/miguel-rf/aegispay-devsecops-hub)<br>
  The reasoning, in Spanish: a [STRIDE threat model](https://github.com/miguel-rf/aegispay-devsecops-hub/blob/main/docs/threat-model/STRIDE.md), [decision records](https://github.com/miguel-rf/aegispay-devsecops-hub/tree/main/docs/adr), and an [evidence board](https://github.com/miguel-rf/aegispay-devsecops-hub#4-panel-de-verificaci%C3%B3n-y-evidencias-medibles) where a result only goes up once a CI run backs it.

Next up are reusable CI pipelines and a policy engine in Go, then the Kubernetes and Azure platforms.

## Backups built to survive ransomware

<a href="https://github.com/miguel-rf/secure-cloud-vault/blob/a6a76e529c6c21b5297723f0a64ac73eb2328724/iam.tf#L30-L54">
  <picture>
    <source media="(min-width: 601px) and (prefers-color-scheme: light)" srcset="assets/backup-light.svg">
    <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/backup-dark.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/backup-mobile-dark.svg">
    <source media="(max-width: 600px)" srcset="assets/backup-mobile-light.svg">
    <img src="assets/backup-light.svg" alt="An encrypted backup flows one way into an S3 vault with Object Lock on. The backup role can only add. A separate restore role can only read.">
  </picture>
</a>

- [**hardened-backup-agent**](https://github.com/miguel-rf/hardened-backup-agent) [![CI status of hardened-backup-agent](https://img.shields.io/github/actions/workflow/status/miguel-rf/hardened-backup-agent/ci.yml?branch=main&label=CI&style=flat-square)](https://github.com/miguel-rf/hardened-backup-agent/actions/workflows/ci.yml)<br>
  Python command-line tool. It encrypts with AES-256-GCM before anything is uploaded. On restore it checks integrity first, and it rejects archives that try to write outside the target folder.
- [**secure-cloud-vault**](https://github.com/miguel-rf/secure-cloud-vault) [![CI status of secure-cloud-vault](https://img.shields.io/github/actions/workflow/status/miguel-rf/secure-cloud-vault/ci.yml?branch=main&label=CI&style=flat-square)](https://github.com/miguel-rf/secure-cloud-vault/actions/workflows/ci.yml)<br>
  Terraform for the AWS side: S3 Object Lock, a dedicated KMS key, TLS-only access and no static access keys.

## Kiroku

An [Android app](https://github.com/miguel-rf/Kiroku) for following manga series and keeping reading lists, in Kotlin and Jetpack Compose. It has no ads or trackers, never saves your password, and is [ready to install](https://github.com/miguel-rf/Kiroku/releases/latest). [![CI status of Kiroku](https://img.shields.io/github/actions/workflow/status/miguel-rf/Kiroku/ci.yml?branch=main&label=CI&style=flat-square)](https://github.com/miguel-rf/Kiroku/actions/workflows/ci.yml)

## What I work with

<table>
  <tr><td><b>Languages</b></td><td>Go, Python, SQL, Terraform (HCL), Kotlin, Bash</td></tr>
  <tr><td><b>CI and supply chain</b></td><td>GitHub Actions, Dependabot, govulncheck, Betterleaks, Trivy, Bandit</td></tr>
  <tr><td><b>Cloud and infrastructure</b></td><td>AWS, Azure, Docker</td></tr>
  <tr><td><b>Application and data security</b></td><td>STRIDE, OWASP API Top 10, PostgreSQL row-level security, AES-256-GCM</td></tr>
  <tr><td><b>EU regulation</b></td><td>DORA, Cyber Resilience Act, NIS2, ENS</td></tr>
</table>
