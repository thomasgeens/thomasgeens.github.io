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

This is **not production-ready yet**. What I can say is what the tests prove. Every build runs the AD CS suite on real **Windows Server 2022** Azure VMs:

- a **standalone root CA** on Standard and Premium keys: RSA 2048, RSA-HSM 4096 and ECDSA P-256 (software and HSM);
- a **standalone subordinate CA** on a Key Vault key;
- certificate issuance, CRL publication and restarting the CA service;
- **renewing the CA certificate**, with the same key and with a new key;
- MSI install, upgrade and uninstall.

The README quick start and the troubleshooting commands are executed **verbatim** on such a VM. The full matrix passes on Windows Server 2019, 2022 and 2025, Desktop Experience and Server Core alike. Every quarter a lab run adds an **enterprise CA** in a throwaway domain with an **Online Responder (OCSP)** whose signing key is in Key Vault too, **AD FS token signing**, a **DNSSEC key signing key** and **RSA decryption** (both new in v0.2.0, below), plus a 26-hour long-running signing and CRL test.

### Renewing a CA with a new key

A CA certificate expires, and at some point you want a fresh key with it. AD CS does that in place, but it wants to *create* the new key through the KSP, and this provider doesn't generate CA keys. So you create it in Key Vault first and list it under `new_keys` in `config.json`, named after the CA plus its key index (`SECOTRON Root CA R1(1)`). When AD CS asks for that key during `certutil -renewCert`, the KSP adopts the Key Vault key instead of generating one. The old key stays configured, because AD CS keeps signing CRLs with it for the certificates it issued. The steps are in [the renewal docs](https://docs.secotron.eu/ksp/setups/adcs-ca-renewal/).

Releases are **immutable**, ship with an **SBOM** and carry signed **build-provenance attestations** you can check with `gh attestation verify`. From v0.1.1 the MSI, the provider DLL and the tool are also **Authenticode-signed by SECOTRON** through Microsoft's Artifact Signing, timestamped, so Windows and App Control see a verified publisher. The C runtime is linked statically, so there's no Visual C++ redistributable to install. A winget package (`SECOTRON.AzureKeyVaultKSP`) follows once it's listed.

### Update: v0.2.0, keys it creates and RSA decryption

*Added 23 December 2026.* The renewal trick above, a fixed name listed in `config.json`, fails for software that names its keys itself. The Windows DNS server is the textbook case: its DNSSEC key master asks for a brand-new random name, a GUID such as `{EE60E711-…}`, on **every** signing attempt. So there is no name to list in advance.

v0.2.0 adds **opt-in key creation**. List a process under `create` in `config.json`, here `dns.exe`, with a vault and the key types it may use. When the DNS server finalizes its new key, the provider creates it in Key Vault (sign-only unless decryption is asked for, never exportable), names it after the GUID, tags it with that name, the server and the process, and records the binding so the DNS server finds it again after a restart:

```json
"create": {
  "dns.exe": { "vault": "https://kv-dnssec.vault.azure.net", "kty": ["RSA-HSM"], "prefix": "dnssec-" }
}
```

Creating keys is a right Azure can only grant on a **whole vault**, so that vault holds DNSSEC keys and nothing else; the provider even refuses a `create` vault that also holds a configured CA key. A small custom role, `KSP Key Creator`, grants create, read, sign and (optionally) delete, but no purge, backup or restore. When the DNS server deletes an old key during a rollover, the key is soft-deleted in Key Vault if the role allows it; if not, the delete fails and nothing changes. The [DNSSEC guide](https://docs.secotron.eu/ksp/setups/dnssec-ksk/) has the steps. In the lab the zone is signed, the RRSIG over the DNSKEY set comes from Key Vault, and one surprise turned up: the DNS server creates **two** keys per KSK, the active one and a pre-published standby for the next rollover.

The same release lets RSA keys **decrypt** through Key Vault (`RSA-OAEP-256`, `RSA-OAEP`, `RSA1_5`), when the key's `key_ops` and the identity's role allow it; encryption runs locally with the public key. Whether a principal may decrypt is Azure RBAC's call, so a CA keeps its sign-only role. Key agreement (ECDH) stays out: Key Vault has no such operation.

*v0.2.1, the same day*, is a bug-fix release: a retried key creation no longer reuses a key with different operations, and a misspelled setting in `config.json`, silently ignored before, now logs a warning (event 101).

## Try it

You need an Azure VM running Windows Server with a managed identity, and a Key Vault in which that identity is allowed to sign. The short version:

1. Create the CA key in Key Vault, HSM-backed if your vault supports it:

   ```bash
   az keyvault key create --vault-name kv-pki --name secotron-root-ca-r1 --kty RSA-HSM --size 4096 --ops sign
   ```

2. Give the VM's managed identity **Key Vault Crypto User** on that key (or, tighter, the repo's `CA Key Signer` custom role), never on the whole vault.
3. Install the KSP on the VM ([latest release](https://github.com/SECOTRON/azure-key-vault-key-storage-provider/releases/latest)) and map the CA name to the key in `%ProgramData%\SECOTRON\AKV-KSP\config.json`. The MSI locks that folder to SYSTEM and Administrators; if you create it yourself, lock it the same way (the README shows the `icacls` lines). Check it with `secotron-akv-ksp status` (0 = healthy).
4. Install AD CS on the Key Vault key:

   ```powershell
   Install-AdcsCertificationAuthority -CAType StandaloneRootCA `
     -CryptoProviderName "RSA#SECOTRON Azure Key Vault Key Storage Provider" `
     -KeyContainerName "SECOTRON Root CA R1" -HashAlgorithmName SHA256 -ValidityPeriod Years -ValidityPeriodUnits 20 -Force
   ```

A word on that name: the key container name becomes the CA name. I use the scheme public CAs use, `<Organisation> <Role> CA <Type><Generation>`: **SECOTRON Root CA R1**, **SECOTRON IM SSL CA X1** for the issuing TLS CA, **SECOTRON SSL Interception CA S1** for a TLS-inspection proxy. The letter names the type, the number the generation, so a new key gets `R2` instead of reusing a name ([more on CA naming](https://docs.secotron.eu/ksp/concepts/ca-naming/)).

The [README](https://github.com/SECOTRON/azure-key-vault-key-storage-provider#readme) has the full quick start and the [troubleshooting guide](https://docs.secotron.eu/ksp/operations/troubleshooting/) the "it doesn't work" part. Please try it on a **test CA first**.

## License

The code is under the **Functional Source License 1.1 with an Apache-2.0 future license (FSL-1.1-ALv2)**. You're free to use and modify it, including to run your own CA. The one thing you can't do is offer it as a competing commercial product. Each release automatically becomes Apache-2.0 two years after it ships.

## Testers wanted

The quickest way to get this past pre-release is more environments. Some things are implemented and unit-tested, but I've never run them on real infrastructure, so I don't call them supported:

- **Azure Arc-enabled servers** (a CA on-premises or in another cloud, with the Arc managed identity)
- **Managed HSM**, and new-key renewal on HSM keys
- sovereign clouds, on-premises service principals, private endpoints, proxies and TLS inspection
- RSA 3072 and ECDSA P-384 / P-521, other Windows Server versions, clustered AD CS
- an enterprise CA and OCSP in a real forest, and high signing volumes
- **DNSSEC** in a real zone with a DS record at the parent, KSK rollover, HSM keys
- applications that **decrypt** with a CNG key: S/MIME, CMS (`Unprotect-CmsMessage`)

If you can try one of these, even in a lab, the [testers wanted page](https://docs.secotron.eu/ksp/testers-wanted/) says what to check and how to report it. A short "it worked on X" helps too. Or mail [support@secotron.eu](mailto:support@secotron.eu).

## Sponsors

If it saves you an HSM bill, consider giving back a small part of the difference through [GitHub Sponsors](https://github.com/sponsors/thomasgeens) or [Buy Me a Coffee](https://www.buymeacoffee.com/thomas.geens). Companies that need an invoice: mail [support@secotron.eu](mailto:support@secotron.eu) and SECOTRON issues one.

More about the product on the [SECOTRON product page](https://www.secotron.eu/products/azure-key-vault-ksp/) and the [project page]({% link _projects/azure-key-vault-ksp.md %}).
