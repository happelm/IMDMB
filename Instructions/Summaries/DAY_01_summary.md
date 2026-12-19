---
redirect_from:
  - /Instructions/Notes/DAY_01_notes.html
title: 'Day 1 summary – Identity first'
---

# Day 1 summary – Identity first

> This page recaps the four lessons of Day 1 in the order of the slides, with the sources behind each statement. It is not a transcript. Points labeled "trainer recommendation" come from field experience, not from Microsoft documentation.

> **Homework for Day 4:** At home, create a fresh Google account (@gmail.com). Day 4 uses it to bind your tenant to Managed Google Play. Neither your work account nor your main private account belongs there.

## At a glance

- Every Intune feature leans on Entra ID: users, groups, device objects, licenses and Conditional Access all live there.
- Sign in phishing-resistant (Windows Hello for Business, FIDO2, passkeys) and demand MFA before anyone registers or enrolls a device.
- Single sign-on only works when AD and Entra ID share one routable UPN suffix. That is the reason for the custom domain.
- Password hash synchronization is the sign-in default. Seamless SSO is a legacy feature. Protect the sync server like a domain controller (Tier 0).
- A domain-joined computer reaches Entra ID only after the client has started the hybrid join and written `userCertificate`.
- New Windows devices are Entra joined. Hybrid join is reserved for the domain-joined devices you already have.
- Target security groups, keep users and devices in separate groups, and use assignment filters where timing matters.

## Your lab pod

| System | What it does in this course |
|---|---|
| Lab tenant | Microsoft 365 E5 from GoDeploy, deleted two weeks after launch |
| DC1 | AD DS and DNS for `training.flane`; User1, User2, CL1 and CL2 sit in `OU=Cloud` |
| SRV1 | Microsoft Entra Connect Sync server (Tier 0) |
| SCCM | Configuration Manager, Hyper-V VM on the lab host |
| PKI | One-tier Enterprise CA, Hyper-V VM on the lab host – stays off; AD already distributes its root certificate in `training.flane` |
| CL1, CL2 | Domain joined with the ConfigMgr client, used by User1/User2 – hybrid joined on Day 2 |
| CL3, CL4 | Waiting in OOBE – Entra join on Day 2, Windows Autopilot on Day 3 |

Online participants open the vLab from the Remote Labs Services portal (`https://portal.remotelabs.io/`). The lab files are in `C:\Scripts` on the vLab host.

- Do all exercises **on the lab host**, not on your own notebook. A corporate browser is normally signed in to your production tenant, and working in the wrong tenant is the most frequent and most dangerous lab mistake.
- Two weeks after launch the tenant is gone for good. Don't store anything there that you need later.

| Portal | URL | You use it for |
|---|---|---|
| Microsoft 365 admin center | admin.cloud.microsoft | Users, licenses, domains and their DNS records |
| Microsoft Entra admin center | entra.microsoft.com | Users, groups, devices, custom domains, Entra Connect, Conditional Access |
| Microsoft Intune admin center | intune.microsoft.com | Devices, apps, endpoint security, tenant administration |

Some Intune admin center entries, Conditional Access among them, are Entra pages underneath. *Access denied* there points to a missing Entra role, not a missing Intune role.

## Lesson 1.1 – Identity foundation: Entra ID and Intune

**Why Entra ID comes first**

- Intune can't run on its own. Identities, groups, device objects, Conditional Access and licensing are all provided by Microsoft Entra ID, so solid Entra knowledge is the entry ticket to Intune.
- Entra ID is not a cloud copy of Active Directory. It has no OUs, no GPOs and no Kerberos domain in the classic sense; it is an identity provider for cloud apps and modern authentication.

**Sign-in and MFA**

- Phishing defeats passwords and weak MFA alike. Push notifications in Microsoft Authenticator use number matching by default.
- These methods resist phishing: Windows Hello for Business, FIDO2 security keys and passkeys, and certificate-based authentication. Windows Hello is phishing-resistant because its key is tied to the device TPM and to the sign-in origin; the fingerprint or face only unlocks that key on the device.
- NIST SP 800-63B and the BSI no longer recommend changing passwords on a schedule. Change a password when there is a concrete reason.
- Every Entra account keeps a password that you can't delete. For passwordless users, Microsoft documents replacing it with a random 64-character value that nobody knows. For synced users, do the scrambling in on-premises AD.
- Since 2025, the Microsoft Intune admin center, the Entra admin center and the Azure portal demand MFA.
- Keep prompts rare: with good single sign-on, users see fewer MFA prompts and still read the ones they get. Prompt overload breeds MFA fatigue.
- Ask for MFA when a device is registered or enrolled, so that unknown devices can't slip into the tenant.

Sources: [Authentication methods](https://learn.microsoft.com/entra/identity/authentication/concept-authentication-methods) · [Mandatory MFA for admin portals](https://learn.microsoft.com/entra/identity/authentication/concept-mandatory-multifactor-authentication) · [NIST SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html) · [Remove password usage from Microsoft Entra ID](https://learn.microsoft.com/entra/identity/authentication/how-to-plan-password-scramble-phishing-resistant-passwordless-authentication)

Exercise: [1.1 – Launch and secure your lab tenant](../Exercises/EXERCISE_01_1_launch-and-secure-your-lab-tenant.html)

## Lesson 1.2 – Your own domain in Microsoft 365

- For single sign-on, the user's UPN suffix must be identical on-premises and in the cloud. You can rename neither `training.flane` nor the `onmicrosoft.com` domain, so a third, routable domain is used in both places: as an additional UPN suffix in AD and as a verified custom domain in Entra ID.
- Entra ID verifies the domain through a TXT record. Microsoft 365 then asks for the records that mail and Intune need: MX, `autodiscover`, SPF and two Intune CNAMEs.
- The Intune CNAMEs are `enterpriseregistration` → `enterpriseregistration.windows.net` and `enterpriseenrollment` → `enterpriseenrollment-s.manage.microsoft.com`. Windows only needs them when automatic enrollment isn't used and the enrollment server has to be found from the user's email address.
- On or soon after **December 15, 2026**, Microsoft stops supporting CNAME auto-discovery for Windows MDM-only enrollment (Message Center MC1509780, updated December 15, 2026 – the earlier date was January 15, 2027). Devices already enrolled carry on; new users type the enrollment server address by hand. Entra join with automatic enrollment never relies on these records.
- Anyone who can change these DNS records can take down Microsoft 365 for the whole company, from mail to Teams. Lock down access to your DNS provider.

Sources: [Enable auto-discovery of the Intune enrollment server](https://learn.microsoft.com/intune/device-enrollment/windows/create-cname-autodiscovery) · [Intune Customer Success blog: Preparing for end of support for CNAME auto-discovery in Windows MDM-only enrollment](https://techcommunity.microsoft.com/blog/intunecustomersuccess/preparing-for-end-of-support-for-cname-auto-discovery-in-windows-mdm-only-enroll/4564973/)

Exercise: [1.2 – Verify your domain and create the DNS records](../Exercises/EXERCISE_01_2_verify-your-domain-and-create-the-dns-records.html)

## Lesson 1.3 – Bring AD identities to the cloud

**Three ways to check a password**

| | Password hash sync (PHS) | Pass-through auth (PTA) | Federation |
|---|---|---|---|
| Who validates the password | Entra ID | AD, through agents on-premises | Your federation service on-premises |
| If on-premises is down | Users still sign in | Sign-in fails | Sign-in fails |
| AD logon hours and expiry apply at sign-in | No | Yes | Yes |
| Additional servers | None | At least three agents (Tier 0) | AD FS farm plus proxies (Tier 0) |
| When to use it | As the default | When AD restrictions must apply | Not for new deployments |

- **PHS:** Connect Sync never sends the password. It sends a hash of the AD password hash, salted per user and run through 1,000 iterations of HMAC-SHA256.
- **PTA:** plan for at least three agents and protect their servers as Tier 0.
- **Federation** with AD FS or a third-party provider is no longer the recommendation for new deployments.
- **Seamless SSO** is legacy. Entra joined and hybrid joined Windows 10/11 devices get single sign-on from the Primary Refresh Token. Where Seamless SSO is still in use, roll over its Kerberos key regularly.

**Connect Sync or Cloud Sync**

| | Connect Sync | Cloud Sync |
|---|---|---|
| Where it runs | Windows Server with SQL (Express) | Lightweight provisioning agents, configuration in the cloud |
| Redundancy | Second server in staging mode, switched over by hand | Several agents active at once |
| Devices for hybrid join | Yes | Yes |
| Outlook | Retired once Cloud Sync reaches feature parity (no date yet) | Microsoft's strategic tool |

- Both tools can run in parallel as long as their scopes don't overlap.
- Connect Sync can't run active/active. The supported standby is a second server in **staging mode**: it imports and synchronizes but exports nothing until you switch it over.
- The sync server is Tier 0. Control over it means control over your identities.
- Filter by OU; group filtering is for pilots. Taking an OU out of scope deletes its objects in Entra ID, and users can be restored for 30 days. The accidental-delete threshold (default 500) stops mass deletions.
- The default SQL Express database handles roughly 100,000 objects.
- **Writeback:** self-service password reset for synced users depends on password writeback. Groups are provisioned to AD through Cloud Sync. User provisioning from Entra ID to AD is in preview in Cloud Sync. Cloud Kerberos trust takes over from device writeback.
- **Computers:** Connect Sync only picks up computers whose `userCertificate` attribute holds the certificate the client wrote during hybrid join. A domain-joined client therefore stays invisible in Entra ID until it starts the hybrid join (once the SCP exists). After the next sync cycle it shows as **Pending** until registration finishes.

**Wizard choices in Exercise 1.3**

| Setting | Reason |
|---|---|
| **Customize** instead of Express | `training.flane` isn't routable, so the UPN suffix must be your verified custom domain |
| Password hash synchronization | The default; sign-in survives an on-premises outage |
| Enable single sign-on **cleared** | Seamless SSO is legacy; joined Windows devices use the PRT |
| Only `OU=Cloud` in scope, no group filtering | Group filtering is meant for pilots |
| **Create new AD account** for the sync | Never sync with a domain admin; the wizard blocks it anyway |
| Password writeback **on** | Enables self-service password reset for synced users |
| Continue although not every UPN suffix is verified | `training.flane` can never be verified; only users with the custom suffix matter |

Attributes that come from AD are read-only in Entra ID. Change them in Active Directory; the next sync carries the change over.

Sources: [Connect Sync](https://learn.microsoft.com/entra/identity/hybrid/connect/how-to-connect-sync-whatis) · [Cloud Sync](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/what-is-cloud-sync) · [Staging server](https://learn.microsoft.com/entra/identity/hybrid/connect/how-to-connect-sync-staging-server) · [PHS](https://learn.microsoft.com/entra/identity/hybrid/connect/how-to-connect-password-hash-synchronization) · [Seamless SSO](https://learn.microsoft.com/entra/identity/hybrid/connect/how-to-connect-sso) · [Entra ID to AD provisioning (preview)](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/overview-provision-entra-id-to-active-directory) · [Default sync rules for computers](https://learn.microsoft.com/entra/identity/hybrid/connect/concept-azure-ad-connect-sync-default-configuration#out-of-box-rules-from-on-premises-to-microsoft-entra-id)

Exercise: [1.3 – Synchronize AD users with Connect Sync](../Exercises/EXERCISE_01_3_synchronize-ad-users-with-connect-sync.html)

## Lesson 1.4 – Ownership, licenses, groups and Company Portal

**Device strategy and ownership**

- Ownership decides how deeply a device is managed. The tighter the management, the more sensitive the data the device may reach, and the less freedom its user keeps. Conditional Access combines the compliance state reported by Intune with signals such as location and risk.
- Most platforms offer several enrollment methods. Android alone has personally owned work profile, corporate-owned work profile, fully managed, dedicated, and AOSP for devices without Google Mobile Services. Pick deliberately: switching methods later means resetting the device.
- Windows can be MDM-enrolled, and Microsoft Edge can be protected with app protection on unmanaged Windows devices. Windows Information Protection has been retired.
- Windows Server isn't managed through Intune MDM. Defender for Endpoint security settings management can still push endpoint security policies to servers.
- **Recommendation:** Entra join for new Windows devices; hybrid join only for devices that are already in the domain.
- **Trainer recommendation: keep personal (BYOD) Windows PCs out of Intune.** Windows can't separate private and corporate data – WIP tried and was retired – so MDM on a private PC gives IT far too much reach into private data, a privacy problem waiting to happen. Personal Android and iOS/iPadOS devices are a different story: the work profile and user enrollment separate the data by design.
- **Architecture choices:** cloud-only (Intune alone), co-management (ConfigMgr and Intune split the workloads), tenant attach (ConfigMgr devices appear in the Intune admin center without Intune management).

**Licenses**

- Microsoft 365 E3/E5, EMS E3/E5 and Business Premium include Intune Plan 1. The same bundles bring Entra ID P1, which automatic enrollment, dynamic groups and Conditional Access require.
- **From July 2026:** Microsoft 365 E3 adds Intune Plan 2, Remote Help and Advanced Analytics. E5/E7 also add Endpoint Privilege Management, Cloud PKI and Enterprise App Management. Every other plan, Business Premium included, gets the Intune Suite only as a separate subscription.
- Frontline licenses restrict the Microsoft 365 apps, not Intune management. With F3, the Microsoft 365 mobile apps are only licensed on screens of 10.9 inches or smaller. F1 has no desktop apps, and its web and mobile apps are read-only.
- Security Copilot: since November 2025, Microsoft 365 E5/E7 include 400 SCU per month for every 1,000 user licenses (capped at 10,000). Without E5, a provisioned SCU costs $4 per hour. *Trainer's assessment:* 0.4 SCU per user per month is too little for real use.
- Remote Help covers Windows, macOS and Android, but not iOS/iPadOS. Unattended sessions are possible on Windows (corporate, physical, Entra or hybrid joined) and on Android dedicated devices.

Sources: [Intune planning guide](https://learn.microsoft.com/intune/fundamentals/planning-guide) · [Frontline licensing](https://learn.microsoft.com/microsoft-365/frontline/switch-from-enterprise-to-frontline) · [Security Copilot inclusion](https://learn.microsoft.com/copilot/security/security-copilot-inclusion) · [Remote Help](https://learn.microsoft.com/intune/intune-service/fundamentals/remote-help)

**Groups**

- Assign to security groups, and keep users and devices in separate groups.
- Dynamic groups need Entra ID P1; a tenant can hold up to 15,000 of them. Their membership updates with a delay, so time-critical assignments go to **All devices** plus an assignment filter.
- The rule builder doesn't offer every operator. Type rules with `-match` (regular expressions) into the text box, and use `-match` sparingly.
- Android reports a different OS type per enrollment method (`AndroidEnterprise`, `AndroidForWork`, …), so match with `-startsWith "Android"`.
- `deviceTrustType` is `AzureAD` for Entra joined, `ServerAD` for hybrid joined and `Workplace` for registered devices.
- Windows 11 reports versions as `10.0.2xxxx`: 26H2 is build 26300, 26H1 is build 28000. Windows Server reports `deviceOSType` "Windows Server", so a rule on `deviceOSType -eq "Windows"` leaves servers out.
- Only an admin can change a device category; the user can't.

**Company Portal and terms**

- Ship the Company Portal to Windows devices early. Users install apps from it, see their devices and find the IT contact details there.
- Branding is set in Tenant administration → Customization → Default (edit). Hiding Remove and Reset on corporate devices only works in that default policy. Up to 25 further policies can target user groups.
- Two ways to make users accept terms exist: Intune terms and conditions, and Entra terms of use. The Entra variant, enforced through Conditional Access, is the more flexible one.

Sources: [Dynamic membership rules](https://learn.microsoft.com/entra/identity/users/groups-dynamic-membership) · [Windows 11 release information](https://learn.microsoft.com/windows/release-health/windows11-release-information) · [Terms and conditions](https://learn.microsoft.com/intune/intune-service/enrollment/terms-and-conditions-create)

Exercise: [1.4 – Build device groups and brand the Company Portal](../Exercises/EXERCISE_01_4_build-device-groups-and-brand-the-company-portal.html)

## Trainer recommendations

- Keep portals and object names in English; error messages and documentation are much easier to match.
- Use the description fields: who created an object, and why it was changed.
- Automate. AI makes scripts quick to write – make sure you understand what you run.

## Your exercises today

1. Exercise 1.1: launched the Microsoft 365 E5 lab tenant, protected the admin account with MFA and freed licenses.
2. Exercise 1.2: added and verified the custom domain and created every Microsoft 365 and Intune DNS record.
3. Exercise 1.3: installed Entra Connect Sync on SRV1 with PHS and password writeback, synchronized `OU=Cloud` and licensed User1 and User2.
4. Exercise 1.4: created the dynamic groups `All Windows 11 Devices` and `All Android Devices` and branded the Company Portal.

## Coming up on Day 2 – Managing Windows devices

Who may enroll which device, delegated administration with scope tags, CL3 into Entra join, CL1 and CL2 into hybrid join, ConfigMgr cloud attach, configuration profiles and the move from Group Policy.

## Further reading

- [Microsoft Intune documentation](https://learn.microsoft.com/intune/)
- [Microsoft Entra hybrid identity documentation](https://learn.microsoft.com/entra/identity/hybrid/)
