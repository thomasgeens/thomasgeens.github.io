---
layout: project
title: "SECOTRON Azure Key Vault KSP"
description: "A Windows CNG Key Storage Provider that keeps AD CS certificate authority keys in Azure Key Vault, not on the server."
github: "https://github.com/SECOTRON/azure-key-vault-key-storage-provider"
demo: "https://www.secotron.eu/products/azure-key-vault-ksp/"
demo_label: "Product page"
related_post: azure-key-vault-ksp-for-ad-cs
---

A Windows **CNG Key Storage Provider** for Active Directory Certificate Services (AD CS). The CA signs certificates and CRLs as usual, but every signature is an Azure Key Vault `sign` call: the private key **never leaves Key Vault** (Standard, Premium HSM or Managed HSM).

![Architecture: AD CS calls Windows CNG (ncrypt.dll), which calls the SECOTRON Azure Key Vault KSP. The KSP gets a token from the VM's managed identity via IMDS and sends only the digest to Azure Key Vault (Standard, Premium or Managed HSM), which returns the signature. The private key never leaves Key Vault.]({{ '/assets/img/azure-key-vault-ksp/architecture.dark.svg' | relative_url }}){: .diagram-dark width="1122" height="602" loading="lazy" decoding="async"}
![Architecture: AD CS calls Windows CNG (ncrypt.dll), which calls the SECOTRON Azure Key Vault KSP. The KSP gets a token from the VM's managed identity via IMDS and sends only the digest to Azure Key Vault (Standard, Premium or Managed HSM), which returns the signature. The private key never leaves Key Vault.]({{ '/assets/img/azure-key-vault-ksp/architecture.light.svg' | relative_url }}){: .diagram-light width="1122" height="602" loading="lazy" decoding="async"}
{: .diagram }

## Features

- RSA 2048 / 3072 / 4096 (PKCS#1 v1.5, SHA-256/384/512) and ECDSA P-256 / P-384 / P-521
- Key Vault **Standard** (FIPS 140 Level 1), **Premium** (FIPS 140-3 Level 3 HSM, per Microsoft's docs) and **Managed HSM**
- **Managed identity** (recommended); service principal with a certificate or a secret in LSA private data (supported, discouraged)
- Hardened after an independent security review: caller restriction, locked configuration, LSA-stored secrets, strict host allowlists
- Private endpoints, firewalled vaults, HTTPS proxies and TLS inspection
- Sign-only: verification runs locally, keys are never created, imported or exported
- Windows Event Log with stable event IDs; optional Application Insights
- Immutable releases with SBOM and build-provenance attestations; statically linked C runtime
- About **$1 to $5 per key per month** on Premium, instead of an HSM pair

## Status

Pre-release. Treat the CA server, its identity and the vault as Tier 0: see the [security model](https://github.com/SECOTRON/azure-key-vault-key-storage-provider/blob/main/docs/TECHNICAL.md#-security-model). A standalone root CA (issue, CRL, restart, renew) is tested on Standard and Premium keys on Windows Server Azure VMs; enterprise and subordinate CAs and OCSP are not tested yet.

## Links

- [Source, quick start and releases on GitHub](https://github.com/SECOTRON/azure-key-vault-key-storage-provider)
- [Technical reference](https://github.com/SECOTRON/azure-key-vault-key-storage-provider/blob/main/docs/TECHNICAL.md), [compliance notes](https://github.com/SECOTRON/azure-key-vault-key-storage-provider/blob/main/docs/COMPLIANCE.md) and [troubleshooting](https://github.com/SECOTRON/azure-key-vault-key-storage-provider/blob/main/TROUBLESHOOTING.md)
- [SECOTRON product page](https://www.secotron.eu/products/azure-key-vault-ksp/)
- Blog post: [Keeping an AD CS CA key in Azure Key Vault with a custom KSP]({% link _snipdumps/2026-12-18-azure-key-vault-ksp-for-ad-cs.md %})
- Support the work: [GitHub Sponsors](https://github.com/sponsors/thomasgeens) (invoice on request via [support@secotron.eu](mailto:support@secotron.eu))

License: FSL-1.1-ALv2 (becomes Apache-2.0 two years after each release).
