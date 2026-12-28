---
layout: snipdump
title: "Keeping an AD CS CA key in Azure Key Vault with a custom KSP"
date: 2026-12-18
tags: [windows, adcs, pki, azure, keyvault, cng, hsm]
categories: [code]
language: powershell
description: "SECOTRON Azure Key Vault KSP: a CNG Key Storage Provider that lets AD CS sign with a key that never leaves Azure Key Vault, and the Azure gotcha that hides third-party providers from AD CS setup."
related_project: azure-key-vault-ksp
---

## The problem

Every Active Directory Certificate Services (AD CS) deployment has one secret that matters more than anything else: the CA's private key. Whoever holds it can issue certificates your whole estate trusts.

The textbook answer is an HSM. That works, but it means buying hardware (or a cloud HSM), running it, patching it, backing it up and paying for it, often for a CA that signs a handful of certificates a day. If the CA already runs on an Azure VM, it feels odd to bolt on a separate HSM when **Azure Key Vault** sits right next to it: keys that can't be exported, Azure RBAC, audit logging, and on **Key Vault Premium**, HSM-backed keys validated to FIPS 140-3 Level 3.

What was missing is the glue: AD CS doesn't talk to Key Vault. So I wrote that glue.

![Comparison: a key on the CA server can be copied and has no hardware protection; a network HSM appliance protects the key but costs tens of thousands of euros plus support; Key Vault with the SECOTRON KSP keeps the key in Key Vault, with FIPS 140 Level 3 on Premium HSM keys, for about 1 to 5 dollars per key per month.]({{ '/assets/img/azure-key-vault-ksp/comparison.dark.svg' | relative_url }}){: .diagram-dark width="1122" height="574" loading="lazy" decoding="async"}
![Comparison: a key on the CA server can be copied and has no hardware protection; a network HSM appliance protects the key but costs tens of thousands of euros plus support; Key Vault with the SECOTRON KSP keeps the key in Key Vault, with FIPS 140 Level 3 on Premium HSM keys, for about 1 to 5 dollars per key per month.]({{ '/assets/img/azure-key-vault-ksp/comparison.light.svg' | relative_url }}){: .diagram-light width="1122" height="574" loading="lazy" decoding="async"}
{: .diagram }

## The approach: a CNG Key Storage Provider

AD CS doesn't care where its key lives. It asks Windows' **Cryptography API: Next Generation (CNG)** for a key, and CNG hands the work to a **Key Storage Provider (KSP)**. The Microsoft Software KSP stores keys on disk; HSM vendors ship their own KSP DLLs that forward the operations to their hardware.

**SECOTRON Azure Key Vault KSP** is such a DLL, but its "hardware" is Key Vault:

- Every signature AD CS asks for becomes a Key Vault `sign` call. The private key **never leaves Key Vault**.
- It authenticates with the VM's **Azure managed identity**, so there are no secrets, certificates or client IDs to store on the CA server. **Azure Arc-enabled servers** are new: the same managed identity idea for a CA outside Azure (implemented, not yet validated on a real Arc server). Otherwise a **service principal** works too (a certificate preferred, or a secret kept in LSA private data), but I [discourage it](https://docs.secotron.eu/ksp/concepts/authentication/): a credential that can sign with your CA key then lives on the CA server.
- Keys are created in Key Vault and referenced **by name** in a small JSON config file.
- Signature **verification** runs locally with BCrypt and the public key; it never calls Key Vault.
- It supports **RSA** (PKCS#1 with SHA-256/384/512) and **ECDSA**, on Key Vault Standard (software keys) and Premium (HSM-backed keys). Tested: RSA 2048 and 4096, ECDSA P-256. RSA 3072, P-384, P-521 and Managed HSM use the same code paths, but I haven't run them on real infrastructure yet.
- Diagnostics go to the **Windows Event Log** with stable event IDs. Optional **Application Insights** telemetry exists, but it's off by default.

Here is how the pieces fit together:

![Architecture: AD CS calls Windows CNG (ncrypt.dll), which calls the SECOTRON Azure Key Vault KSP. The KSP gets a token from the VM's managed identity via IMDS and sends only the digest to Azure Key Vault (Standard or Premium), which returns the signature. The private key never leaves Key Vault.]({{ '/assets/img/azure-key-vault-ksp/architecture.dark.svg' | relative_url }}){: .diagram-dark width="1122" height="602" loading="lazy" decoding="async"}
![Architecture: AD CS calls Windows CNG (ncrypt.dll), which calls the SECOTRON Azure Key Vault KSP. The KSP gets a token from the VM's managed identity via IMDS and sends only the digest to Azure Key Vault (Standard or Premium), which returns the signature. The private key never leaves Key Vault.]({{ '/assets/img/azure-key-vault-ksp/architecture.light.svg' | relative_url }}){: .diagram-light width="1122" height="602" loading="lazy" decoding="async"}
{: .diagram }

And this is what happens when the CA signs something:

![Signing flow: on open, the KSP maps the CA key name SECOTRON Root CA R1 to a Key Vault key URI, gets a managed identity token from IMDS and fetches the public key. For every certificate or CRL, NCryptSignHash goes through ncrypt.dll to the KSP, which posts the digest to Key Vault's sign operation and returns the signature.]({{ '/assets/img/azure-key-vault-ksp/signing-flow.dark.svg' | relative_url }}){: .diagram-dark width="1122" height="882" loading="lazy" decoding="async"}
![Signing flow: on open, the KSP maps the CA key name SECOTRON Root CA R1 to a Key Vault key URI, gets a managed identity token from IMDS and fetches the public key. For every certificate or CRL, NCryptSignHash goes through ncrypt.dll to the KSP, which posts the digest to Key Vault's sign operation and returns the signature.]({{ '/assets/img/azure-key-vault-ksp/signing-flow.light.svg' | relative_url }}){: .diagram-light width="1122" height="882" loading="lazy" decoding="async"}
{: .diagram }

The repo has a more detailed [architecture diagram](https://docs.secotron.eu/ksp/) too.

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

The fix is small: register the KSP **directly after the Microsoft Software Key Storage Provider** in the CNG provider priority list. AD CS setup now finds it before it reaches the failing provider. No registry deletions, no reboot. Because another installer can reorder that list later, `secotron-akv-ksp status` checks it (exit code 3 names the failing provider ahead of it) and running `secotron-akv-ksp install` again puts the KSP back in place.

![Provider order: by default AD CS setup stops at the Microsoft Azure Integrated HSM KSP, which fails on most Azure VM sizes, so the SECOTRON KSP is never seen. Registered directly after the Microsoft Software Key Storage Provider, the SECOTRON KSP is found before the failing provider.]({{ '/assets/img/azure-key-vault-ksp/provider-order.dark.svg' | relative_url }}){: .diagram-dark width="1122" height="432" loading="lazy" decoding="async"}
![Provider order: by default AD CS setup stops at the Microsoft Azure Integrated HSM KSP, which fails on most Azure VM sizes, so the SECOTRON KSP is never seen. Registered directly after the Microsoft Software Key Storage Provider, the SECOTRON KSP is found before the failing provider.]({{ '/assets/img/azure-key-vault-ksp/provider-order.light.svg' | relative_url }}){: .diagram-light width="1122" height="432" loading="lazy" decoding="async"}
{: .diagram }

> **Notice**
> If you build or deploy any third-party KSP on Azure VMs and AD CS can't see it, check the provider order before you check your own code.
{: .admonition .notice }

## Which vault tier?

The difference is how the key is protected:

- **Standard**: software keys, FIPS 140 Level 1. Fine for a lab or a low-assurance internal CA.
- **Premium**: HSM-backed keys (`RSA-HSM` / `EC-HSM`), FIPS 140-3 Level 3 according to Microsoft's docs. My default for production root and issuing CAs.
- **Managed HSM**: also Level 3, but a single-tenant HSM pool where **you** hold the security domain. That's the "HSM under the CA's exclusive control" some requirements ask for, and it may support a publicly trusted issuing CA: confirm that with your auditor. The KSP speaks the same API to it, but I haven't run it against a Managed HSM yet: [testers wanted](https://docs.secotron.eu/ksp/testers-wanted/).

The repo's [compliance notes](https://docs.secotron.eu/ksp/security/compliance/) map this setup to ISO 27001, NIS2, CIS, CSA CCM, the CA/Browser Forum requirements, PCI DSS v4.0.1 (when the CA key is in scope) and NIST, so you have a starting point for your own evidence. It's not legal or audit advice: your auditor decides.

And the money part: a Premium HSM key costs roughly **$1 to $5 per key per month**, against tens of thousands of euros for a redundant pair of network HSMs plus support.

## Security: what it guards, and what it can't

The provider went through an independent security review and was hardened accordingly:

- **Caller restriction**: only SYSTEM, elevated administrators and accounts you list in `allowed_callers` can open or sign with a CA key. Everyone else gets an access-denied error and an event in the log.
- **Locked configuration**: the MSI creates the configuration folder for SYSTEM and Administrators only, and the provider refuses a `config.json` that anyone else could have written.
- **No secrets in files**: with a managed identity there is nothing to store; a service principal secret goes into LSA private data (`secotron-akv-ksp set-secret`).
- **Strict allowlists**: tokens only ever go to Key Vault, Managed HSM and Entra ID hosts of the Azure clouds, every operation has a 45-second budget, and signatures are verified locally.

What it can't do is protect the key from the CA server itself. Any process on the VM can ask the instance metadata service (IMDS) for the managed identity's token, and Azure roles that can run code on the VM are, in effect, signing rights. So treat the **CA VM, its resource group, its identity and the vault as Tier 0**, like your domain controllers: restrict IMDS, disable public network access on the vault, and use the narrow `CA Key Signer` custom role from the repo. The [security model](https://docs.secotron.eu/ksp/security/security-model/) spells it all out. An admin can sign while they control the server, just like with a network HSM, but they can't walk away with the key.

## Status: pre-release, and honest about it

This is **not production-ready yet**. What I can say is what the tests prove: every build runs the AD CS suite end to end on real Azure VMs (Windows Server 2019, 2022 and 2025, Desktop and Core): standalone root and subordinate CAs on software and HSM keys, issuance, CRL publication, CA renewal and the MSI. The README quick start runs **verbatim** on such a VM. Every quarter a lab run adds an enterprise CA with an Online Responder, AD FS token signing, a DNSSEC key signing key and a 26-hour signing test. Details: [how it's tested](https://docs.secotron.eu/ksp/reference/how-it-is-tested/).

Releases are **immutable**, ship with an SBOM and build-provenance attestations, and the MSI, DLL and tool are **Authenticode-signed by SECOTRON**. Install the MSI, or use Chocolatey (`choco install secotron-akv-ksp`); winget follows once it's listed.

## Since then

- **Renewing with a new key**: AD CS wants to create the new key itself, so you create it in Key Vault first and the KSP adopts it during `certutil -renewCert` ([renewal docs](https://docs.secotron.eu/ksp/setups/adcs-ca-renewal/)).
- **v0.2: keys it creates, and RSA decryption**: software that names its own keys, like the DNS server's DNSSEC key master, gets them created in a vault dedicated to them, opt-in per process ([DNSSEC guide](https://docs.secotron.eu/ksp/setups/dnssec-ksk/)). RSA keys can decrypt through Key Vault when the role allows it; a CA stays sign-only.
- **v0.3: guided setup**: `secotron-akv-ksp configure` tests the token, the key and a signature against Key Vault before it writes the config, works unattended from Azure VM user data or MSI properties, and migrates older configs ([unattended setup](https://docs.secotron.eu/ksp/get-started/unattended/)).

Everything newer is in the [changelog](https://github.com/SECOTRON/azure-key-vault-key-storage-provider/blob/main/CHANGELOG.md).

## Try it

You need an Azure VM running Windows Server with a managed identity, and a Key Vault key it may sign with. The [quick start](https://docs.secotron.eu/ksp/get-started/quickstart/) gets you to a working root CA in five steps; please try it on a **test CA first**. One tip: the key container name becomes the CA name, so pick it well. I use the scheme public CAs use, like **SECOTRON Root CA R1** ([more on CA naming](https://docs.secotron.eu/ksp/concepts/ca-naming/)).

## License

The code is under the **Functional Source License 1.1 with an Apache-2.0 future license (FSL-1.1-ALv2)**. You're free to use and modify it, including to run your own CA. The one thing you can't do is offer it as a competing commercial product. Each release automatically becomes Apache-2.0 two years after it ships.

## Testers wanted

The quickest way past pre-release is more environments. Several things are implemented but never run on real infrastructure, such as **Azure Arc-enabled servers**, **Managed HSM** and an **enterprise CA in a real forest**. If you can try one, even in a lab, the [testers wanted page](https://docs.secotron.eu/ksp/testers-wanted/) says what to check. A short "it worked on X" helps too, or mail [support@secotron.eu](mailto:support@secotron.eu).

## Sponsors

If it saves you an HSM bill, consider giving back a small part of the difference through [GitHub Sponsors](https://github.com/sponsors/thomasgeens) or [Buy Me a Coffee](https://www.buymeacoffee.com/thomas.geens). Companies that need an invoice: mail [support@secotron.eu](mailto:support@secotron.eu) and SECOTRON issues one.

More about the product on the [SECOTRON product page](https://www.secotron.eu/products/azure-key-vault-ksp/) and the [project page]({% link _projects/azure-key-vault-ksp.md %}).
