<div align="center">

# Nathan Shepherd

Identity, access and endpoint security

### Stronger sign-ins. Fewer admin rights.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Passkeys-e6edf3?style=flat-square">
  <img alt="Passkeys" src="https://img.shields.io/badge/Passkeys-24292f?style=flat-square">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Conditional_Access-e6edf3?style=flat-square">
  <img alt="Conditional Access" src="https://img.shields.io/badge/Conditional_Access-24292f?style=flat-square">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/PIM-e6edf3?style=flat-square">
  <img alt="PIM" src="https://img.shields.io/badge/PIM-24292f?style=flat-square">
</picture>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nathan-marcus-shepherd)
[![CV](https://img.shields.io/badge/CV-1f883d?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiI+PHBhdGggZD0iTTQgMS41aDUuNUwxMyA1djkuNUg0eiIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIxLjUiIHN0cm9rZS1saW5lam9pbj0icm91bmQiLz48cGF0aCBkPSJNOS41IDEuNVY1SDEzTTYgOC41aDVNNiAxMWg1IiBmaWxsPSJub25lIiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjEuNSIvPjwvc3ZnPg==)](./Nathan_Shepherd_CV.pdf)

</div>

**One in five users still signed in with SMS, voice or software-token MFA. Now none of them do.**

I lead workforce identity and endpoint security projects from design to handover, for organisations running Active Directory, Entra ID and Intune.

## How I work

Tightening security is easy in theory, but doing it without locking people out is the hard part. I start with data, using PowerShell and Microsoft Graph to see what a change will do and who it will affect, before and during rollout. If something goes wrong, that same data shows me exactly what to restore, and nothing reaches users without CAB approval. Then I bring people with me. Clear communication and short training videos drive adoption.

## What I've delivered

**Identity**

- Moved 500 staff from per-user MFA to the Authentication methods policy. The 21% still on SMS, voice or software OATH moved to Microsoft Authenticator or passkeys, and the legacy methods were disabled.
- Put FIDO2 YubiKeys on every admin account, enforced through a Conditional Access authentication strength, and moved admin roles to just-in-time activation in PIM.
- Built emergency access accounts with phishing-resistant authentication, protected by a restricted management administrative unit and monitored with custom KQL alerts in Log Analytics.

**Endpoint**

- Led the rollout of BeyondTrust Endpoint Privilege Management to 200+ devices in departments that had admin rights, removing standing administrative rights and providing controlled elevation.
- Moved Mac sign-in from domain join to Platform SSO with Secure Enclave keys, giving Mac users passwordless, phishing-resistant sign-in.
- Deployed Cisco Umbrella DNS-layer security to all end-user devices, with domain controller DNS forwarders pointing at Umbrella.

## Write-ups

- **[Phishing-resistant MFA rollout](https://github.com/nmshepherd/phishing-resistant-mfa-case-study)** (case study): moving 500 staff off weak MFA ahead of Microsoft's 1 February 2027 cut-off, with no one left without a working method.
- **[Emergency access accounts](https://github.com/nmshepherd/emergency-access-accounts-case-study)** (design guide): how I'd set up break-glass accounts in Entra ID, covering authentication, Conditional Access exclusions, RMAU protection, alerting and testing.

## Toolkit

**Identity:** Entra ID, Active Directory, Conditional Access, passkeys and FIDO2, PIM, SSO and federation (SAML, OIDC), SCIM, RBAC and least privilege

**Endpoint:** Intune, Windows Autopilot, macOS Platform SSO, Microsoft Defender for Endpoint, Windows LAPS, BeyondTrust EPM, Cisco Umbrella

**Automation and monitoring:** PowerShell, Microsoft Graph, KQL and Log Analytics

## Certifications

- **SC-300:** Microsoft Certified: Identity and Access Administrator Associate (May 2026)
- **AZ-900:** Microsoft Certified: Azure Fundamentals (January 2026)

## Get in touch

Open to identity, access (IAM) and endpoint security engineering roles in Edinburgh or remote. The quickest way to reach me is [LinkedIn](https://www.linkedin.com/in/nathan-marcus-shepherd).
