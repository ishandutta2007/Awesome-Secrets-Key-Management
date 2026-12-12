![Awesome Secrets & Key Management](./assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔐 Awesome-Secrets-Key-Management

## 🛡️ Top Secrets & Key Management Ecosystem

**Curated List of SaaS/Enterprise Platforms & Open-Source GitHub Projects**  

*Focused on Dynamic Secrets Engines, Key Management Services (KMS), GitOps Encrypted Secrets (SOPS / Sealed Secrets), Kubernetes External Secrets, Secret Scanning & Enterprise Credential Vaults*  

**Last updated: December 2026** 📅

This repository tracks notable **SaaS/enterprise platforms** and **open-source projects** for **Secrets & Key Management**. These systems securely store, rotate, inject, and audit API keys, database credentials, TLS/SSH certificates, and cryptographic master keys across cloud workloads, Kubernetes clusters, CI/CD pipelines, and developer workstations.

**Examples** include Oracle Cloud Infrastructure Vault, HashiCorp Vault, AWS Secrets Manager, Doppler, Infisical, 1Password Secrets Automation, CyberArk Conjur, Akeyless, Azure Key Vault, and Google Cloud Secret Manager (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for open-source secrets engines and KMS platforms, GitOps file-encryption utilities, Kubernetes secret operators, secret leak scanners, and self-hosted team password vaults — ideal for DevSecOps engineers, platform architects, SREs, and backend developers.

Contributions welcome! 🤝 Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global **Secrets Management** market is valued at approximately **$4.2B–$4.6B** (with **Enterprise Key Management / KMaaS** adding another **$3.2B–$4.5B** in 2026), growing at a **13%–15% CAGR** driven by cloud-native adoption, zero-trust mandates, and machine-identity sprawl. The sector is **moderately fragmented** across hyperscaler KMS tools, independent SecretOps startups, and open-source vaults, though it is undergoing **rapid consolidation** as major players acquire category leaders (e.g., IBM acquiring HashiCorp and Palo Alto Networks acquiring CyberArk).

## ☁️ SaaS/Hosted Platforms

Sorted by company size (annual revenue / valuation, descending).

| Platform | Description | Starting Price | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS Secrets Manager & AWS KMS](https://amazon.com)** | Managed AWS service for rotating, managing, and retrieving database credentials, API keys, and HSM-backed cryptographic keys across AWS workloads. | $0.40/secret/month + $0.05 per 10,000 API calls | **30-day free trial** (starts on first secret stored; includes storing, retrieving, and rotating secrets) | ~$638B+ annual revenue (Amazon) |
| **[Google Cloud Secret Manager & Cloud KMS](https://google.com)** | Managed Google Cloud platform for storing API keys, passwords, and certificates with IAM least-privilege controls, versioning, and automated rotation. | $0.06/active secret version/month + $0.03 per 10,000 access ops | **Always Free:** 6 active secret versions, 10,000 access operations, and 3 rotation notifications/month | ~$350B+ annual revenue (Alphabet) |
| **[Azure Key Vault](https://microsoft.com)** | Microsoft cloud service for safeguarding cryptographic keys, X.509 certificates, and application secrets backed by FIPS 140-3 Level 3 HSMs. | $0.03 per 10,000 standard operations ($0 base; $1–$5/key/mo for HSM) | **12-month Azure Free Account** for new users (Key Vault has $0 base cost, billed per operation from day 1) | ~$245B+ annual revenue (Microsoft) |
| **[HashiCorp Vault & HCP Vault Secrets](https://hashicorp.com)** | Industry-standard identity-based secrets and encryption management platform offering dynamic just-in-time database/cloud credentials, PKI, and automated rotation. | $0.03/hr+ (HCP Vault Dedicated) | **HCP Vault Secrets free tier sunsetted**; self-hosted **Vault Community Edition** is free forever (BSL 1.1) | ~$63B annual revenue (IBM; acquired HashiCorp for $6.4B) |
| **[Oracle Cloud Infrastructure (OCI) Vault](https://oracle.com)** | Managed cloud encryption key management (HSM-backed KMS) and secrets storage service for centrally governing cryptographic keys and application credentials. | ~$0.53/month per extra HSM key version (software keys free) | **Always Free:** Unlimited software-protected keys, 20 HSM key versions, and 150 Vault secrets | ~$53B+ annual revenue (Oracle) |
| **[CyberArk Conjur Cloud](https://cyberark.com)** | Enterprise machine identity and secrets management platform engineered to secure non-human credentials across CI/CD pipelines, containers, and multi-cloud workloads. | ~$20,000+/year (enterprise quote-based) | **Temporary PoC/evaluation** via sales; self-hosted **Conjur Open Source** is free forever | ~$1.36B annual revenue (CyberArk FY25; acquired by Palo Alto Networks for ~$21.1B) |
| **[1Password Secrets Automation](https://1password.com)** | Enterprise secrets management solution bridging human password vaults with automated infrastructure pipelines, Kubernetes operators, and CLI/SDK injection. | $24.95/month (Teams Starter, up to 10 users) or $8.99/user/month (Business) | **14-day free trial** (full Secrets Automation & developer tools; up to 10–20 users on Teams Starter) | ~$6.8B valuation |
| **[Infisical Cloud](https://infisical.com)** | Open-source-powered SecretOps and KMS platform offering centralized secret syncing, dynamic database leases, internal PKI, and secret leak prevention. | $20/identity/month (billed annually) or $23/identity/month (monthly) | **Free forever:** Up to 5 identities (human or machine), unlimited projects, 600 req/min API rate limit | $600M valuation (Oct 2026 Series B) |
| **[Akeyless Vault](https://akeyless.io)** | SaaS-based unified Secrets Management and KMS platform powered by patented Distributed Fragments Cryptography (DFC™) with zero-knowledge architecture. | Metered enterprise pricing (per clients, transactions, connectors) | **Free forever:** Up to 5 clients, 500 static secrets, 5 dynamic & 5 rotated secrets, 1 gateway, 3-day audit logs | ~$16M–$18M est. annual revenue ($79M–$84M funding) |
| **[Doppler](https://doppler.com)** | Developer-friendly cloud SecretOps platform syncing environment variables and secrets seamlessly across local development, CI/CD pipelines, and cloud runtimes. | $21/user/month (Team plan) | **Free forever (Developer):** Up to 3 users, 10 projects, 4 environments/project, 5 config syncs, 3-day audit logs | ~$1M–$10M est. annual revenue (~$45M+ valuation) |

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending).

- **[Vaultwarden (`dani-garcia/vaultwarden`)](https://github.com/dani-garcia/vaultwarden)** [![GitHub_Stars](https://img.shields.io/github/stars/dani-garcia/vaultwarden?style=social&color=white)](https://github.com/dani-garcia/vaultwarden/stargazers)  
  Lightweight, self-hosted open-source Bitwarden-compatible server written in Rust supporting shared organization collections, CLI automation, RBAC, MFA, and audit logs.

- **[Infisical (`Infisical/infisical`)](https://github.com/Infisical/infisical)** [![GitHub_Stars](https://img.shields.io/github/stars/Infisical/infisical?style=social&color=white)](https://github.com/Infisical/infisical/stargazers)  
  Modern, all-in-one open-source SecretOps, KMS, and PKI platform (Doppler/Vault alternative) featuring a polished web UI, SDKs, Kubernetes operator, and secret scanning.

- **[Gitleaks (`gitleaks/gitleaks`)](https://github.com/gitleaks/gitleaks)** [![GitHub_Stars](https://img.shields.io/github/stars/gitleaks/gitleaks?style=social&color=white)](https://github.com/gitleaks/gitleaks/stargazers)  
  Fast, lightweight open-source SAST tool for detecting hardcoded secrets, API keys, and tokens across Git repositories, commits, and pre-commit hooks.

- **[TruffleHog (`trufflesecurity/trufflehog`)](https://github.com/trufflesecurity/trufflehog)** [![GitHub_Stars](https://img.shields.io/github/stars/trufflesecurity/trufflehog?style=social&color=white)](https://github.com/trufflesecurity/trufflehog/stargazers)  
  Comprehensive open-source secret scanner capable of discovering, classifying, and actively verifying 800+ credential types across Git, S3, Docker images, and filesystems.

- **[age (`FiloSottile/age`)](https://github.com/FiloSottile/age)** [![GitHub_Stars](https://img.shields.io/github/stars/FiloSottile/age?style=social&color=white)](https://github.com/FiloSottile/age/stargazers)  
  Simple, modern, and secure open-source file encryption tool and Go library widely paired with SOPS for GitOps secrets encryption without PGP complexity.

- **[Mozilla SOPS (`getsops/sops`)](https://github.com/getsops/sops)** [![GitHub_Stars](https://img.shields.io/github/stars/getsops/sops?style=social&color=white)](https://github.com/getsops/sops/stargazers)  
  Ubiquitous open-source editor and CLI for encrypting YAML, JSON, ENV, and INI files in Git using AWS KMS, GCP KMS, Azure Key Vault, age, or PGP keys.

- **[Bitwarden Server (`bitwarden/server`)](https://github.com/bitwarden/server)** [![GitHub_Stars](https://img.shields.io/github/stars/bitwarden/server?style=social&color=white)](https://github.com/bitwarden/server/stargazers)  
  Official open-source Bitwarden backend infrastructure for self-hosted password, credential, and secrets management.

- **[git-secrets (`awslabs/git-secrets`)](https://github.com/awslabs/git-secrets)** [![GitHub_Stars](https://img.shields.io/github/stars/awslabs/git-secrets?style=social&color=white)](https://github.com/awslabs/git-secrets/stargazers)  
  AWS Labs utility that prevents you from committing passwords, AWS keys, and other sensitive information to a Git repository.

- **[Git-Crypt (`AGWA/git-crypt`)](https://github.com/AGWA/git-crypt)** [![GitHub_Stars](https://img.shields.io/github/stars/AGWA/git-crypt?style=social&color=white)](https://github.com/AGWA/git-crypt/stargazers)  
  Transparent file encryption in Git repositories allowing developers to collaborate on mixed public/private repos seamlessly.

- **[OpenBao (`openbao/openbao`)](https://github.com/openbao/openbao)** [![GitHub_Stars](https://img.shields.io/github/stars/openbao/openbao?style=social&color=white)](https://github.com/openbao/openbao/stargazers)  
  Linux Foundation open-source, community-driven fork of HashiCorp Vault providing dynamic secrets, encryption-as-a-service (Transit), PKI, and identity-based access control.

- **[Bitnami Sealed Secrets (`bitnami-labs/sealed-secrets`)](https://github.com/bitnami-labs/sealed-secrets)** [![GitHub_Stars](https://img.shields.io/github/stars/bitnami-labs/sealed-secrets?style=social&color=white)](https://github.com/bitnami-labs/sealed-secrets/stargazers)  
  Popular Kubernetes controller and CLI (`kubeseal`) enabling teams to encrypt Kubernetes `Secret` manifests into safe `SealedSecret` CRDs stored directly in Git.

- **[gopass (`gopasspw/gopass`)](https://github.com/gopasspw/gopass)** [![GitHub_Stars](https://img.shields.io/github/stars/gopasspw/gopass?style=social&color=white)](https://github.com/gopasspw/gopass/stargazers)  
  Slightly more awesome standard UNIX password manager for teams, written in Go and built on Git and GPG/age.

- **[External Secrets Operator (`external-secrets/external-secrets`)](https://github.com/external-secrets/external-secrets)** [![GitHub_Stars](https://img.shields.io/github/stars/external-secrets/external-secrets?style=social&color=white)](https://github.com/external-secrets/external-secrets/stargazers)  
  CNCF sandbox Kubernetes operator that synchronizes secrets from OpenBao, Vault, AWS Secrets Manager, GCP, Azure, and Infisical into native Kubernetes Secrets.

- **[Passbolt (`passbolt/passbolt_api`)](https://github.com/passbolt/passbolt_api)** [![GitHub_Stars](https://img.shields.io/github/stars/passbolt/passbolt_api?style=social&color=white)](https://github.com/passbolt/passbolt_api/stargazers)  
  Open-source, OpenPGP-based team password and credential manager engineered for DevOps and security teams with granular sharing and CLI/API access.

- **[dotenvx (`dotenvx/dotenvx`)](https://github.com/dotenvx/dotenvx)** [![GitHub_Stars](https://img.shields.io/github/stars/dotenvx/dotenvx?style=social&color=white)](https://github.com/dotenvx/dotenvx/stargazers)  
  Modern open-source evolution of `dotenv` adding public-key `.env` encryption (`dotenvx encrypt`), multi-environment management, and cross-platform injection.

- **[detect-secrets (`Yelp/detect-secrets`)](https://github.com/Yelp/detect-secrets)** [![GitHub_Stars](https://img.shields.io/github/stars/Yelp/detect-secrets?style=social&color=white)](https://github.com/Yelp/detect-secrets/stargazers)  
  Yelp's enterprise-focused open-source secret scanning client designed to prevent new secrets from entering codebases via baseline allowlisting and pre-commit checks.

- **[Teller (`tellerops/teller`)](https://github.com/tellerops/teller)** [![GitHub_Stars](https://img.shields.io/github/stars/tellerops/teller?style=social&color=white)](https://github.com/tellerops/teller/stargazers)  
  Cloud-native open-source secret management CLI that loads secrets from multiple vaults directly into process memory without touching disk.

- **[SPIRE (`spiffe/spire`)](https://github.com/spiffe/spire)** [![GitHub_Stars](https://img.shields.io/github/stars/spiffe/spire?style=social&color=white)](https://github.com/spiffe/spire/stargazers)  
  CNCF project eliminating static API secrets altogether by issuing short-lived cryptographic SVID workload identities automatically.

- **[Keywhiz (`square/keywhiz`)](https://github.com/square/keywhiz)** [![GitHub_Stars](https://img.shields.io/github/stars/square/keywhiz?style=social&color=white)](https://github.com/square/keywhiz/stargazers)  
  Square's open-source system for managing and distributing secrets and TLS certificates to infrastructure hosts over mutual TLS (mTLS).

- **[Chamber (`segmentio/chamber`)](https://github.com/segmentio/chamber)** [![GitHub_Stars](https://img.shields.io/github/stars/segmentio/chamber?style=social&color=white)](https://github.com/segmentio/chamber/stargazers)  
  Segment's CLI tool for managing secrets by storing them in AWS SSM Parameter Store and injecting them into environments.

- **[Secrets Store CSI Driver (`kubernetes-sigs/secrets-store-csi-driver`)](https://github.com/kubernetes-sigs/secrets-store-csi-driver)** [![GitHub_Stars](https://img.shields.io/github/stars/kubernetes-sigs/secrets-store-csi-driver?style=social&color=white)](https://github.com/kubernetes-sigs/secrets-store-csi-driver/stargazers)  
  Official Kubernetes SIG driver mounting secrets and certificates stored in external enterprise vaults directly into pods as ephemeral in-memory volumes.

- **[Kamaji / Knox (`pinterest/knox`)](https://github.com/pinterest/knox)** [![GitHub_Stars](https://img.shields.io/github/stars/pinterest/knox?style=social&color=white)](https://github.com/pinterest/knox/stargazers)  
  Pinterest's open-source service for storing, rotating, and distributing cryptographic keys, TLS private keys, and service credentials across server fleets.

- **[SoftHSM2 (`opendnssec/SoftHSMv2`)](https://github.com/opendnssec/SoftHSMv2)** [![GitHub_Stars](https://img.shields.io/github/stars/opendnssec/SoftHSMv2?style=social&color=white)](https://github.com/opendnssec/SoftHSMv2/stargazers)  
  Open-source software implementation of a Hardware Security Module (PKCS#11) used for cryptographic key storage and testing.

- **[Phase (`phasehq/console`)](https://github.com/phasehq/console)** [![GitHub_Stars](https://img.shields.io/github/stars/phasehq/console?style=social&color=white)](https://github.com/phasehq/console/stargazers)  
  Open-source end-to-end encrypted secrets management platform for developers and DevOps teams to manage and sync environment variables across apps and CI/CD.

- **[CyberArk Conjur Open Source (`cyberark/conjur`)](https://github.com/cyberark/conjur)** [![GitHub_Stars](https://img.shields.io/github/stars/cyberark/conjur?style=social&color=white)](https://github.com/cyberark/conjur/stargazers)  
  Enterprise-grade open-source secrets manager built for authenticating and authorizing containers, microservices, and CI/CD pipelines via declarative RBAC policies.

- **[Pass (`zx2c4/password-store`)](https://github.com/zx2c4/password-store)** [![GitHub_Stars](https://img.shields.io/github/stars/zx2c4/password-store?style=social&color=white)](https://github.com/zx2c4/password-store/stargazers)  
  Classic, minimalist UNIX open-source password and secret manager storing GPG-encrypted files inside a standard Git repository for auditable team sharing.

- **[EnvKey (`envkey/envkey`)](https://github.com/envkey/envkey)** [![GitHub_Stars](https://img.shields.io/github/stars/envkey/envkey?style=social&color=white)](https://github.com/envkey/envkey/stargazers)  
  Open-source, end-to-end encrypted configuration and secrets manager for teams, apps, and DevOps workflows.

- **[Cosmian KMS (`Cosmian/kms`)](https://github.com/Cosmian/kms)** [![GitHub_Stars](https://img.shields.io/github/stars/Cosmian/kms?style=social&color=white)](https://github.com/Cosmian/kms/stargazers)  
  High-performance open-source Key Management System written in Rust implementing the OASIS KMIP protocol for cryptographic key lifecycle and envelope encryption.

- **[Barbican (`openstack/barbican`)](https://github.com/openstack/barbican)** [![GitHub_Stars](https://img.shields.io/github/stars/openstack/barbican?style=social&color=white)](https://github.com/openstack/barbican/stargazers)  
  OpenStack's open-source REST API for secure storage, provisioning, and management of symmetric/asymmetric keys, passwords, and X.509 certificates.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Secrets-Key-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Secrets-Key-Management&type=date&legend=top-left)

## 💖 Support

Thank you for visiting **Awesome-Secrets-Key-Management**! 🙏 If you find this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new tools
- 📢 **Share** it with your DevSecOps, SRE, and platform engineering teams

☕ **Buy me a coffee** via my [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007) to support ongoing curation and maintenance!
