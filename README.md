# Awesome-Secrets-Key-Management

# Top Secrets & Key Management Ecosystem

**Curated List of SaaS/Enterprise Platforms & Open-Source GitHub Projects**  
*Focused on Dynamic Secrets Engines, Key Management Services (KMS), GitOps Encrypted Secrets (SOPS / Sealed Secrets), Kubernetes External Secrets, Secret Scanning & Enterprise Credential Vaults*  
**Last updated: December 2026**

This repository tracks notable **SaaS/enterprise platforms** and **open-source projects** for **Secrets & Key Management**. These systems securely store, rotate, inject, and audit API keys, database credentials, TLS/SSH certificates, and cryptographic master keys across cloud workloads, Kubernetes clusters, CI/CD pipelines, and developer workstations.

**Examples** include Oracle Cloud Infrastructure Vault, HashiCorp Vault, AWS Secrets Manager, Doppler, Infisical, 1Password Secrets Automation, CyberArk Conjur, Akeyless, Azure Key Vault, and Google Cloud Secret Manager (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for open-source secrets engines and KMS platforms, GitOps file-encryption utilities, Kubernetes secret operators, secret leak scanners, and self-hosted team password vaults — ideal for DevSecOps engineers, platform architects, SREs, and backend developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Cloud Infrastructure (OCI) Vault](https://oracle.com)**  
  Managed cloud encryption key management (HSM-backed KMS) and secrets storage service for centrally governing cryptographic keys and application credentials.

- **[HashiCorp Vault & HCP Vault Secrets](https://hashicorp.com)**  
  Industry-standard identity-based secrets and encryption management platform offering dynamic just-in-time database/cloud credentials, PKI, and automated rotation.

- **[AWS Secrets Manager & AWS KMS](https://amazon.com)**  
  Managed AWS service for rotating, managing, and retrieving database credentials, API keys, and HSM-backed cryptographic keys across AWS workloads.

- **[Doppler](https://doppler.com)**  
  Developer-friendly cloud SecretOps platform syncing environment variables and secrets seamlessly across local development, CI/CD pipelines, and cloud runtimes.

- **[Infisical Cloud](https://infisical.com)**  
  Open-source-powered SecretOps and KMS platform offering centralized secret syncing, dynamic database leases, internal PKI, and secret leak prevention.

- **[1Password Secrets Automation](https://1password.com)**  
  Enterprise secrets management solution bridging human password vaults with automated infrastructure pipelines, Kubernetes operators, and CLI/SDK injection.

- **[CyberArk Conjur Cloud](https://cyberark.com)**  
  Enterprise machine identity and secrets management platform engineered to secure non-human credentials across CI/CD pipelines, containers, and multi-cloud workloads.

- **[Akeyless Vault](https://akeyless.io)**  
  SaaS-based unified Secrets Management and KMS platform powered by patented Distributed Fragments Cryptography (DFC™) with zero-knowledge architecture.

- **[Azure Key Vault](https://microsoft.com)**  
  Microsoft cloud service for safeguarding cryptographic keys, X.509 certificates, and application secrets backed by FIPS 140-3 Level 3 HSMs.

- **[Google Cloud Secret Manager & Cloud KMS](https://google.com)**  
  Managed Google Cloud platform for storing API keys, passwords, and certificates with IAM least-privilege controls, versioning, and automated rotation.

## Open-Source GitHub Projects

- **[OpenBao (`openbao/openbao`)](https://github.com)**  
  Linux Foundation open-source, community-driven fork of HashiCorp Vault providing dynamic secrets, encryption-as-a-service (Transit), PKI, and identity-based access control.

- **[Infisical (`Infisical/infisical`)](https://github.com)**  
  Modern, all-in-one open-source SecretOps, KMS, and PKI platform (Doppler/Vault alternative) featuring a polished web UI, SDKs, Kubernetes operator, and secret scanning.

- **[Phase (`phasehq/console`)](https://github.com)**  
  Open-source end-to-end encrypted secrets management platform for developers and DevOps teams to manage and sync environment variables across apps and CI/CD.

- **[CyberArk Conjur Open Source (`cyberark/conjur`)](https://github.com)**  
  Enterprise-grade open-source secrets manager built for authenticating and authorizing containers, microservices, and CI/CD pipelines via declarative RBAC policies.

- **[Mozilla SOPS (`getsops/sops`)](https://github.com)**  
  Ubiquitous open-source editor and CLI for encrypting YAML, JSON, ENV, and INI files in Git using AWS KMS, GCP KMS, Azure Key Vault, age, or PGP keys.

- **[age (`FiloSottile/age`)](https://github.com)**  
  Simple, modern, and secure open-source file encryption tool and Go library widely paired with SOPS for GitOps secrets encryption without PGP complexity.

- **[Bitnami Sealed Secrets (`bitnami-labs/sealed-secrets`)](https://github.com)**  
  Popular Kubernetes controller and CLI (`kubeseal`) enabling teams to encrypt Kubernetes `Secret` manifests into safe `SealedSecret` CRDs stored directly in Git.

- **[External Secrets Operator (`external-secrets/external-secrets`)](https://github.com)**  
  CNCF sandbox Kubernetes operator that synchronizes secrets from OpenBao, Vault, AWS Secrets Manager, GCP, Azure, and Infisical into native Kubernetes Secrets.

- **[Secrets Store CSI Driver (`kubernetes-sigs/secrets-store-csi-driver`)](https://github.com)**  
  Official Kubernetes SIG driver mounting secrets and certificates stored in external enterprise vaults directly into pods as ephemeral in-memory volumes.

- **[Vaultwarden (`dani-garcia/vaultwarden`) & Bitwarden Server (`bitwarden/server`)](https://github.com)**  
  Self-hosted open-source password and secrets vault servers supporting shared organization collections, CLI automation, RBAC, MFA, and audit logs.

- **[Passbolt (`passbolt/passbolt_api`)](https://github.com)**  
  Open-source, OpenPGP-based team password and credential manager engineered for DevOps and security teams with granular sharing and CLI/API access.

- **[Gitleaks (`gitleaks/gitleaks`)](https://github.com)**  
  Fast, lightweight open-source SAST tool for detecting hardcoded secrets, API keys, and tokens across Git repositories, commits, and pre-commit hooks.

- **[TruffleHog (`trufflesecurity/trufflehog`)](https://github.com)**  
  Comprehensive open-source secret scanner capable of discovering, classifying, and actively verifying 800+ credential types across Git, S3, Docker images, and filesystems.

- **[detect-secrets (`Yelp/detect-secrets`)](https://github.com)**  
  Yelp's enterprise-focused open-source secret scanning client designed to prevent new secrets from entering codebases via baseline allowlisting and pre-commit checks.

- **[Kamaji / Knox (`pinterest/knox`)](https://github.com)**  
  Pinterest's open-source service for storing, rotating, and distributing cryptographic keys, TLS private keys, and service credentials across server fleets.

- **[Cosmian KMS (`Cosmian/kms`)](https://github.com)**  
  High-performance open-source Key Management System written in Rust implementing the OASIS KMIP protocol for cryptographic key lifecycle and envelope encryption.

- **[Barbican (`openstack/barbican`)](https://github.com)**  
  OpenStack's open-source REST API for secure storage, provisioning, and management of symmetric/asymmetric keys, passwords, and X.509 certificates.

- **[Keywhiz (`square/keywhiz`)](https://github.com)**  
  Square's open-source system for managing and distributing secrets and TLS certificates to infrastructure hosts over mutual TLS (mTLS).

- **[dotenvx (`dotenvx/dotenvx`)](https://github.com)**  
  Modern open-source evolution of `dotenv` adding public-key `.env` encryption (`dotenvx encrypt`), multi-environment management, and cross-platform injection.

- **[Pass (`zx2c4/password-store`)](https://github.com)**  
  Classic, minimalist UNIX open-source password and secret manager storing GPG-encrypted files inside a standard Git repository for auditable team sharing.

### Additional Strong Open-Source Options

- **[SoftHSM2 (`opendnssec/SoftHSMv2`)](https://github.com)** for an open-source software implementation of a Hardware Security Module (PKCS#11) used for cryptographic key storage and testing.
- **[SPIRE (`spiffe/spire`)](https://github.com)** for eliminating static API secrets altogether by issuing short-lived cryptographic SVID workload identities automatically.
- **[Teller (`tellerops/teller`)](https://github.com)** for a cloud-native open-source secret management CLI that loads secrets from multiple vaults directly into process memory without touching disk.
- **[Git-Crypt (`AGWA/git-crypt`)](https://github.com)** for transparent file encryption in Git repositories allowing developers to collaborate on mixed public/private repos seamlessly.
