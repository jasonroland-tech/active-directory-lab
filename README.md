# Active Directory in Azure, Built with PowerShell

> **Loom walkthrough (5 min):** _link coming soon_

**Lab 1 of the Lakeview Health identity series.**

**The problem:** Lakeview Health, a mock hospital, needs an on premises identity foundation before anything can move to the cloud: a domain, an OU structure that mirrors the business, security groups for access, and 40 staff accounts with managers. Building that by hand is slow and error prone, and HR data arrives as a spreadsheet.

**What I built:** a Windows Server 2025 domain controller in Azure, locked down and set to shut down nightly, then the entire directory (6 OUs, 5 groups, 40 users with managers) created from an HR style CSV by a PowerShell script with a dry run mode.

**Outcome:** a repeatable directory build in seconds, previewed before every run, logged, with no passwords in code. It becomes the source of truth that syncs to Entra ID in Lab 2.

| | |
| --- | --- |
| **Tools** | Windows Server 2025, Active Directory Domain Services, DNS, PowerShell, Azure Virtual Machines, NSG, VNet |
| **Skills** | AD design (OUs, groups, managers), PowerShell automation, `-WhatIf` change safety, Azure networking basics, cost control |
| **Time** | About 2 hours |

---

## Architecture

```mermaid
flowchart LR
    ME["My laptop<br/>(my IP only)"]
    subgraph Azure["Azure, North Central US, rg-iam-lab"]
        subgraph VNet["VNet 172.16.0.0/24<br/>DNS points to DC01"]
            DC["DC01<br/>Windows Server 2025<br/>AD DS + DNS<br/>static IP 172.16.0.4"]
        end
    end
    CSV["HR CSV<br/>40 staff"] -- "New-LabUsers.ps1<br/>(-WhatIf first)" --> DC
    ME -- "RDP, NSG allows my IP only" --> DC
```

**Directory design**

```
lab.local
└── OU=Hospital
    ├── OU=Clinical       nurses, physicians, nurse manager
    ├── OU=Registration
    ├── OU=Billing
    ├── OU=IT
    ├── OU=Contractors    kept separate: less access, shorter lifespan
    └── OU=Groups         GG-Clinical, GG-Registration, GG-Billing, GG-IT, GG-Contractors
```

OUs organize people and target policy. Security groups grant access. A nurse lives in `OU=Clinical` and gets access through `GG-Clinical`.

---

## How it works

### 1. Build the server safely and cheaply
Windows Server 2025 on a D2as v5 VM with a **static private IP**, RDP allowed **from my IP only**, and **auto shutdown at 11 PM** so it never runs up cost overnight.

<img src="screenshots/01-dc01-static-private-ip.png" width="850" alt="DC01 network settings with static private IP 172.16.0.4">

<img src="screenshots/02-auto-shutdown.png" width="850" alt="Auto shutdown configured for 11 PM">

<img src="screenshots/03-dc01-overview.png" width="850" alt="DC01 virtual machine overview in Azure">

### 2. Promote it to a domain controller
[`Install-LabDomainController.ps1`](scripts/Install-LabDomainController.ps1) installs AD DS and creates the forest `lab.local`. The recovery (DSRM) password is typed at runtime and never stored.

<img src="screenshots/04-server-manager.png" width="850" alt="Server Manager showing AD DS and DNS roles">

<img src="screenshots/05-dc-promotion-success.png" width="850" alt="Domain controller promotion succeeded">

### 3. Point the network's DNS at the domain controller
Domain joins and sign ins find the domain through DNS. If the VNet used Azure's DNS, nothing could locate `lab.local`.

<img src="screenshots/06-vnet-dns-points-to-dc01.png" width="850" alt="VNet custom DNS set to DC01's IP">

### 4. Confirm the domain is healthy
Signed in as a domain account and checked the domain with `Get-ADDomain` and `whoami`.

<img src="screenshots/07-get-addomain-whoami.png" width="850" alt="Get-ADDomain output and whoami showing a domain account">

### 5. Preview every change before making it
[`New-LabUsers.ps1`](scripts/New-LabUsers.ps1) with `-WhatIf` prints every OU, group, user and manager link it *would* create, without touching the directory. Same habit as `terraform plan` in Lab 6.

<img src="screenshots/08-new-labusers-whatif-ous-groups.png" width="850" alt="WhatIf output for OUs and groups">

<img src="screenshots/09-new-labusers-whatif-users-managers.png" width="850" alt="WhatIf output for users and manager relationships">

### 6. Build it for real and verify
The real run created all 40 users with departments, titles, managers and group membership, and wrote a JSON run log.

<img src="screenshots/10-users-created-count-40.png" width="850" alt="Count of 40 users created">

<img src="screenshots/11-user-details-and-gg-clinical.png" width="850" alt="User details and GG-Clinical group membership">

<img src="screenshots/12-aduc-clinical-organization-tab.png" width="850" alt="ADUC Organization tab showing title, department and manager">

---

## Results

| Test | Expected | Result |
| --- | --- | --- |
| VM security | Static IP, RDP from my IP only, nightly shutdown | ✅ |
| Domain | Forest `lab.local` promoted, DNS working, domain sign in | ✅ |
| Dry run | `-WhatIf` lists every change and creates nothing | ✅ |
| Directory build | 6 OUs, 5 groups, 40 users with managers | ✅ |
| Attributes | Department, title and manager populated for sync in Lab 2 | ✅ |

---

## Troubleshooting and lessons learned

- **The cheapest VM sizes aren't offered on every subscription.** B2s and D2s v3 returned `NotAvailableForSubscription`; D2as v5 worked. (The same thing happened again in Lab 8.)
- **Use the subnet's real range.** I first tried `10.0.0.4`, but the subnet was `172.16.0.0/24`. Read the network before assigning addresses.
- **Dry runs should still log.** My first `-WhatIf` run printed "log written" but skipped the file, because `-WhatIf` also applied to the log writes. Fixed with `-WhatIf:$false` on those two lines.

---

## What I'd do in production

- **Two domain controllers** in different availability zones, never one.
- **No public RDP.** Azure Bastion or a VPN, plus just in time VM access.
- **Tiered admin accounts:** separate accounts for domain admin work, and no daily sign in as Domain Admin.
- **Backups and monitoring** of the domain controllers, with alerts on changes to privileged groups.

---

## Run it yourself

```powershell
# On the VM, in an elevated PowerShell window
Set-ExecutionPolicy -Scope Process Bypass
.\scripts\Install-LabDomainController.ps1 -DomainName lab.local -NetbiosName LAB
# after the reboot, signed in as LAB\<admin>
.\scripts\New-LabUsers.ps1 -UpnSuffix <yourtenant>.onmicrosoft.com -WhatIf
.\scripts\New-LabUsers.ps1 -UpnSuffix <yourtenant>.onmicrosoft.com
```

The UPN suffix is the Entra tenant domain so users can sign in to the cloud once synced in Lab 2. More detail: [build log](docs/build-log.md) and [command cheat sheet](docs/cheatsheet.md).

---

## Lakeview Health identity lab series

| # | Lab | Focus |
| --- | --- | --- |
| 1 | **active-directory-lab** (this repo) | Active Directory domain in Azure |
| 2 | [hybrid-identity-lab](https://github.com/jasonroland-tech/hybrid-identity-lab) | AD to Entra ID with Cloud Sync |
| 3 | [identity-lifecycle-jml-lab](https://github.com/jasonroland-tech/identity-lifecycle-jml-lab) | Joiner, mover, leaver automation |
| 4 | [entra-conditional-access-lab](https://github.com/jasonroland-tech/entra-conditional-access-lab) | Conditional Access and break glass |
| 5 | [entra-saml-sso-lab](https://github.com/jasonroland-tech/entra-saml-sso-lab) | SAML single sign on |
| 6 | [okta-terraform-iac](https://github.com/jasonroland-tech/okta-terraform-iac) | Okta managed as code with Terraform |
| 7 | [okta-aws-identity-center](https://github.com/jasonroland-tech/okta-aws-identity-center) | Okta SSO and SCIM into AWS |
| 8 | [azure-rbac-policy-lab](https://github.com/jasonroland-tech/azure-rbac-policy-lab) | Azure RBAC, custom roles and Policy |
| 9 | [entra-pim-access-reviews-lab](https://github.com/jasonroland-tech/entra-pim-access-reviews-lab) | Just in time access and access reviews |
| 12 | [salesforce-access-automation](https://github.com/jasonroland-tech/salesforce-access-automation) | Salesforce provisioning with Okta Workflows (real work) |
| 13 | [okta-wordpress-oidc-migration](https://github.com/jasonroland-tech/okta-wordpress-oidc-migration) | WordPress SSO moved from SAML to OIDC (real work) |
| 14 | [okta-sendgrid-saml-sso](https://github.com/jasonroland-tech/okta-sendgrid-saml-sso) | SendGrid SSO with Okta SAML (real work) |

All names and data are fictional; tenant details are redacted.
