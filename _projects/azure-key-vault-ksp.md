---
layout: project
title: "SECOTRON Azure Key Vault KSP"
description: "A Windows CNG Key Storage Provider that keeps private keys of Windows servers, such as AD CS certificate authorities, OCSP, AD FS and DNSSEC, in Azure Key Vault, not on the server."
github: "https://github.com/SECOTRON/azure-key-vault-key-storage-provider"
demo: "https://www.secotron.eu/products/azure-key-vault-ksp/"
demo_label: "Product page"
related_post: azure-key-vault-ksp-for-ad-cs
---

A Windows **CNG Key Storage Provider** whose private keys live in Azure Key Vault (Standard or Premium HSM). Windows software, such as an AD CS certificate authority, an Online Responder, AD FS or a DNSSEC key signing key, signs through CNG as usual, but every signature is a Key Vault `sign` call: the private key **never leaves Key Vault**.

![Architecture: AD CS calls Windows CNG (ncrypt.dll), which calls the SECOTRON Azure Key Vault KSP. The KSP gets a token from the VM's managed identity via IMDS and sends only the digest to Azure Key Vault (Standard or Premium), which returns the signature. The private key never leaves Key Vault.]({{ '/assets/img/azure-key-vault-ksp/architecture.dark.svg' | relative_url }}){: .diagram-dark width="1122" height="602" loading="lazy" decoding="async"}
![Architecture: AD CS calls Windows CNG (ncrypt.dll), which calls the SECOTRON Azure Key Vault KSP. The KSP gets a token from the VM's managed identity via IMDS and sends only the digest to Azure Key Vault (Standard or Premium), which returns the signature. The private key never leaves Key Vault.]({{ '/assets/img/azure-key-vault-ksp/architecture.light.svg' | relative_url }}){: .diagram-light width="1122" height="602" loading="lazy" decoding="async"}
{: .diagram }

## Features

- RSA 2048 / 4096 (PKCS#1 v1.5, SHA-256/384/512) and ECDSA P-256, on software and HSM keys
- Key Vault **Standard** (FIPS 140 Level 1) and **Premium** (FIPS 140-3 Level 3 HSM, per Microsoft's docs)
- CA certificate **renewal** with the same key or with a new Key Vault key
- **Managed identity** of the Azure VM (recommended); service principal with a certificate or a secret in LSA private data (supported, discouraged)
- Hardened after an independent security review: caller restriction, locked configuration, LSA-stored secrets, strict host allowlists
- **New in v0.3**: `secotron-akv-ksp configure` sets up `config.json` after testing token, key and a signature against Key Vault; unattended install from Azure VM user data, an answers file or MSI properties; `--migrate` for older config files
- Since v0.2: opt-in key creation in a dedicated vault for software that generates its own keys (DNSSEC), and RSA decryption through Key Vault when the key and role allow it
- Verification and encryption run locally; keys are never imported or exported
- Windows Event Log with stable event IDs; optional Application Insights
- Immutable releases with SBOM and build-provenance attestations; statically linked C runtime
- About **$1 to $5 per key per month** on Premium, instead of an HSM pair

## Status

Pre-release. Treat the CA server, its identity and the vault as Tier 0: see the [security model](https://docs.secotron.eu/ksp/security/security-model/). The VM test matrix (weekly and on demand) tests a standalone root and a subordinate CA (issue, CRL, restart, renew with the same or a new key) on Standard and Premium keys, on Azure VMs with Windows Server 2019, 2022 and 2025 (Desktop and Core), including a key the provider creates, signs, decrypts with and deletes. An enterprise CA with OCSP, AD FS token signing, a DNSSEC KSK created in Key Vault and RSA decryption are lab-tested every quarter.

**Testers wanted** for what is implemented but not yet validated: Azure Arc-enabled servers, Managed HSM, RSA 3072 and P-384 / P-521, private endpoints and proxies, sovereign clouds, DNSSEC in real zones, decrypting applications and more. See the [testers wanted page](https://docs.secotron.eu/ksp/testers-wanted/).

## Links

- [Download the latest release](https://github.com/SECOTRON/azure-key-vault-key-storage-provider/releases/latest)
- [Source and quick start on GitHub](https://github.com/SECOTRON/azure-key-vault-key-storage-provider)
- [Documentation](https://docs.secotron.eu/ksp/), [compliance notes](https://docs.secotron.eu/ksp/security/compliance/) and [troubleshooting](https://docs.secotron.eu/ksp/operations/troubleshooting/)
- [SECOTRON product page](https://www.secotron.eu/products/azure-key-vault-ksp/)
- Blog post: [Keeping an AD CS CA key in Azure Key Vault with a custom KSP]({% link _snipdumps/2026-12-18-azure-key-vault-ksp-for-ad-cs.md %})
- Support the work: [GitHub Sponsors](https://github.com/sponsors/thomasgeens) (invoice on request via [support@secotron.eu](mailto:support@secotron.eu))

License: FSL-1.1-ALv2 (becomes Apache-2.0 two years after each release).
