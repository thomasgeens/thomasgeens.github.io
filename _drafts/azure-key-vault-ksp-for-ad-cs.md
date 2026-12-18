---
layout: post
title: "Keeping an AD CS CA key in Azure Key Vault with a custom KSP"
date: 2026-12-18
tags: [windows, adcs, pki, azure, keyvault, cng, hsm]
---

## The problem

Every Active Directory Certificate Services (AD CS) deployment has one secret that matters more than anything else: the CA's private key. Whoever holds it can issue certificates your whole estate trusts.

The textbook answer is an HSM. That works, but it means buying hardware (or a cloud HSM), running it, patching it, backing it up and paying for it, often for a CA that signs a handful of certificates a day. If the CA already runs on an Azure VM, it feels odd to bolt on a separate HSM when **Azure Key Vault** sits right next to it: keys that can't be exported, Azure RBAC, audit logging, and on **Key Vault Premium** or **Managed HSM**, HSM-backed keys validated to FIPS 140-3 Level 3.

What was missing is the glue: AD CS doesn't talk to Key Vault. So I wrote that glue.

![Comparison: a key on the CA server can be copied and has no hardware protection; a network HSM appliance protects the key but costs tens of thousands of euros plus support; Key Vault with the SECOTRON KSP keeps the key in Key Vault, with FIPS 140 Level 3 on Premium or Managed HSM, for about 1 to 5 dollars per key per month.]({{ '/assets/img/azure-key-vault-ksp/comparison.dark.svg' | relative_url }}){: .diagram-dark width="1122" height="574" loading="lazy" decoding="async"}
![Comparison: a key on the CA server can be copied and has no hardware protection; a network HSM appliance protects the key but costs tens of thousands of euros plus support; Key Vault with the SECOTRON KSP keeps the key in Key Vault, with FIPS 140 Level 3 on Premium or Managed HSM, for about 1 to 5 dollars per key per month.]({{ '/assets/img/azure-key-vault-ksp/comparison.light.svg' | relative_url }}){: .diagram-light width="1122" height="574" loading="lazy" decoding="async"}
{: .diagram }

## The approach: a CNG Key Storage Provider

AD CS doesn't care where its key lives. It asks Windows' **Cryptography API: Next Generation (CNG)** for a key, and CNG hands the work to a **Key Storage Provider (KSP)**. The Microsoft Software KSP stores keys on disk; HSM vendors ship their own KSP DLLs that forward the operations to their hardware.

**SECOTRON Azure Key Vault KSP** is such a DLL, but its "hardware" is Key Vault:

- Every signature AD CS asks for becomes a Key Vault `sign` call. The private key **never leaves Key Vault**.
- It authenticates with the VM's **Azure managed identity**, so there are no secrets, certificates or client IDs to store on the CA server.
- Keys are created in Key Vault and referenced **by name** in a small JSON config file.
- It supports **RSA** (PKCS#1 with SHA-256/384/512) and **ECDSA** (P-256, P-384, P-521), on Key Vault Standard (software keys) as well as Premium and Managed HSM (HSM-backed keys).
- Diagnostics go to the **Windows Event Log** with stable event IDs. Optional **Application Insights** telemetry exists, but it's off by default.

Here is how the pieces fit together:

![Architecture: AD CS calls Windows CNG (ncrypt.dll), which calls the SECOTRON Azure Key Vault KSP. The KSP gets a token from the VM's managed identity via IMDS and sends only the digest to Azure Key Vault (Standard, Premium or Managed HSM), which returns the signature. The private key never leaves Key Vault.]({{ '/assets/img/azure-key-vault-ksp/architecture.dark.svg' | relative_url }}){: .diagram-dark width="1122" height="602" loading="lazy" decoding="async"}
![Architecture: AD CS calls Windows CNG (ncrypt.dll), which calls the SECOTRON Azure Key Vault KSP. The KSP gets a token from the VM's managed identity via IMDS and sends only the digest to Azure Key Vault (Standard, Premium or Managed HSM), which returns the signature. The private key never leaves Key Vault.]({{ '/assets/img/azure-key-vault-ksp/architecture.light.svg' | relative_url }}){: .diagram-light width="1122" height="602" loading="lazy" decoding="async"}
{: .diagram }

And this is what happens when the CA signs something:

![Signing flow: on open, the KSP maps the CA key name SECOTRON Root CA R1 to a Key Vault key URI, gets a managed identity token from IMDS and fetches the public key. For every certificate or CRL, NCryptSignHash goes through ncrypt.dll to the KSP, which posts the digest to Key Vault's sign operation and returns the signature.]({{ '/assets/img/azure-key-vault-ksp/signing-flow.dark.svg' | relative_url }}){: .diagram-dark width="1122" height="882" loading="lazy" decoding="async"}
![Signing flow: on open, the KSP maps the CA key name SECOTRON Root CA R1 to a Key Vault key URI, gets a managed identity token from IMDS and fetches the public key. For every certificate or CRL, NCryptSignHash goes through ncrypt.dll to the KSP, which posts the digest to Key Vault's sign operation and returns the signature.]({{ '/assets/img/azure-key-vault-ksp/signing-flow.light.svg' | relative_url }}){: .diagram-light width="1122" height="882" loading="lazy" decoding="async"}
{: .diagram }

The repo has a more detailed [architecture diagram](https://github.com/secotron/azure-key-vault-key-storage-provider/blob/main/docs/diagrams/architecture.png) too.

## What "a KSP" actually has to do

A KSP is a DLL with a table of entry points: open the provider, open a key, get and set properties, sign, and so on. Sounds simple until AD CS starts calling it.

I used Microsoft's **Cryptographic Provider Development Kit** sample KSP as the behavioural reference: when in doubt, do what the sample does. That mattered, because certificate enrollment expects a lot more than "can you sign this hash". It queries provider properties such as **"Max Name Length"**, and it probes capabilities by asking for special **"template" keys** that don't correspond to a real key at all.

Google's open-source Cloud KMS provider was another useful reference, but it doesn't target AD CS and doesn't implement these. Without them, certificate enrollment doesn't work.

## The Azure gotcha: one broken provider hides all the others

This one cost me the most time.

On an Azure VM, I registered the KSP, started AD CS setup and my provider simply **wasn't in the list**. Neither was any other third-party provider. The only hint was a generic error:

```text
The parameter is incorrect 0x80070057
```

It turns out that AD CS setup enumerates key storage providers in order and **stops at the first provider that fails to initialize**. Windows ships a **"Microsoft Azure Integrated HSM Key Storage Provider"**, and on most Azure VM sizes that provider fails to initialize. Everything registered after it is never seen.

I'm not the first to hit this: YubiHSM's vendor knowledge base documents the same symptom for their KSP.

The fix is small: register the KSP **directly after the Microsoft Software Key Storage Provider** in the CNG provider priority list. AD CS setup now finds it before it reaches the failing provider. No registry deletions, no reboot.

![Provider order: by default AD CS setup stops at the Microsoft Azure Integrated HSM KSP, which fails on most Azure VM sizes, so the SECOTRON KSP is never seen. Registered directly after the Microsoft Software Key Storage Provider, the SECOTRON KSP is found before the failing provider.]({{ '/assets/img/azure-key-vault-ksp/provider-order.dark.svg' | relative_url }}){: .diagram-dark width="1122" height="432" loading="lazy" decoding="async"}
![Provider order: by default AD CS setup stops at the Microsoft Azure Integrated HSM KSP, which fails on most Azure VM sizes, so the SECOTRON KSP is never seen. Registered directly after the Microsoft Software Key Storage Provider, the SECOTRON KSP is found before the failing provider.]({{ '/assets/img/azure-key-vault-ksp/provider-order.light.svg' | relative_url }}){: .diagram-light width="1122" height="432" loading="lazy" decoding="async"}
{: .diagram }

> **Notice**
> If you build or deploy any third-party KSP on Azure VMs and AD CS can't see it, check the provider order before you check your own code.
{: .admonition .notice }

## Status: pre-release, and honest about it

This is **not production-ready yet**. What I can say is what the automated tests prove. They run on a **Windows Server 2022** Azure VM and cover:

- a **standalone root CA** on a software RSA key, an HSM-backed RSA key and an HSM-backed ECDSA P-256 key;
- certificate issuance and CRL publication;
- restarting the CA service;
- renewing the CA certificate.

What is **not tested yet**: enterprise CAs, subordinate CAs, OCSP, and other Windows Server versions. Test runs on Windows Server 2019 and 2025 are being added.

## Try it

You need an Azure VM running Windows Server with a managed identity, and a Key Vault in which that identity is allowed to sign. Then:

1. Create the CA key in Key Vault (RSA or EC; HSM-backed if your vault supports it).
2. Install the KSP on the VM and reference the key by name in its JSON config.
3. Install AD CS and select the SECOTRON provider and key during CA setup.

The [repository](https://github.com/secotron/azure-key-vault-key-storage-provider) has the step-by-step instructions. Please try it on a **test CA first**.

## License

The code is under the **Functional Source License 1.1 with an Apache-2.0 future license (FSL-1.1-ALv2)**. You're free to use and modify it, including to run your own CA. The one thing you can't do is offer it as a competing commercial product. Each release automatically becomes Apache-2.0 two years after it ships.

## Looking for testers and sponsors

The quickest way to get this past pre-release is more environments. If you run AD CS on Azure, especially an **enterprise or subordinate CA**, **OCSP**, or **Windows Server 2019 / 2025**, I'd love to hear how it behaves. Open an issue on the repo or mail [support@secotron.eu](mailto:support@secotron.eu).

If it saves you an HSM bill, consider supporting the work through [GitHub Sponsors](https://github.com/sponsors/thomasgeens) or [Buy Me a Coffee](https://www.buymeacoffee.com/thomas.geens).
