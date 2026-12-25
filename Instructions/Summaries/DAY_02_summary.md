---
redirect_from:
  - /Instructions/Notes/DAY_02_notes.html
title: 'Day 2 summary – Managing Windows devices'
---

# Day 2 summary – Managing Windows devices

> This page recaps the seven lessons of Day 2 in the order of the slides, with the sources behind each statement. It is not a transcript. Points labeled "trainer recommendation" come from field experience, not from Microsoft documentation. Links labeled "community" lead to projects outside Microsoft.

## At a glance

- Registered (Entra ID) and enrolled (Intune) are separate states, so the two device lists can differ.
- Enrollment restrictions cap the number of devices per user and decide which platforms and versions may enroll. Devices enrolled by GPO, co-management or Autopilot don't count toward the device limit.
- Intune roles combined with scope groups and scope tags restrict an admin to part of the estate. Entra roles always apply to the whole tenant.
- The MDM user scope controls automatic enrollment. Entra joined devices reach cloud and on-premises resources with single sign-on through the PRT.
- Personal Windows devices stay out: in production, set **Disable MDM enrollment when adding work or school account** to Yes.
- Hybrid join is a chain: SCP, `userCertificate`, sync, registration, MDM enrollment. `dsregcmd /status` and two event logs reveal the failing link.
- Co-managed clients only receive Intune policies for the workloads you have moved to Intune.
- Prefer the settings catalog, then templates, and use custom OMA-URI only as a last resort. Assignment filters narrow targeting by device properties.
- Don't copy GPOs one to one. Group Policy analytics helps you decide what is still worth keeping.

## Lesson 2.1 – Who may enroll which device

**Registration, enrollment and ownership**

- **Registration** creates a device object in Microsoft Entra ID; **enrollment** puts the device under Intune management. A device can be registered without being enrolled, which is why the Entra ID and Intune device lists rarely match exactly.
- Each enrolled device is **Corporate** or **Personal**. Ownership controls what Intune may see and do – the full app inventory or a wipe, for example – and it is available in assignment filters. You can change it later in the device properties.
- Windows enrollment works without the Company Portal: Entra join with automatic enrollment, GPO auto-enrollment and Windows Autopilot all enroll directly. The Company Portal is still needed to install **Available** apps.
- The Intune Management Extension (IME) arrives on its own as soon as the first Win32 app, PowerShell script or remediation targets the device.
- Windows 11 Home is supported, but many CSP settings don't apply to it. *Trainer recommendation:* don't manage Home editions. Linux (Ubuntu 24.04/26.04 LTS, Red Hat Enterprise Linux 9/10) and ChromeOS can be enrolled, with far fewer controls than Windows.
- By default, Intune treats a device without any compliance policy as **Compliant**. Once Conditional Access is in use, Microsoft recommends switching that to **Not compliant** (Endpoint security → Device compliance → Compliance policy settings).
- Device cleanup rules hide Intune devices that haven't checked in for 30 to 270 days. They neither wipe nor retire the device, and the Entra ID object stays.
- Devices deleted in Entra ID land in a soft-deleted state (preview) and can be restored within 30 days, together with their BitLocker recovery keys and LAPS passwords. Restore them in the Entra admin center under **Deleted devices**. Learn still lists only Microsoft Graph and PowerShell for the preview.

**Enrollment restrictions**

- **Device limit restrictions** allow 1 to 15 devices per user. A normal tenant's default allows 5; your course tenant comes with 15.
- **Device platform restrictions** allow or block whole platforms, personally owned devices and OS versions (iOS/iPadOS 26.0 and later, for example).
- Restrictions carry a priority. The highest priority wins, and a new restriction lands directly above the default.
- The Intune device limit ignores devices enrolled through GPO auto-enrollment, co-management, Windows Autopilot, a work account added in Windows Settings, or a device enrollment manager (DEM); they count as shared or admin-enrolled devices. Entra ID keeps a separate limit for joined and registered devices.
- A **device enrollment manager** can enroll up to 1,000 devices. DEM isn't an admin role, and not every enrollment method supports it – Apple automated device enrollment doesn't.

Sources: [Device enrollment guide](https://learn.microsoft.com/intune/device-enrollment/guide) · [Supported operating systems](https://learn.microsoft.com/intune/fundamentals/ref-supported-platforms) · [Compliance policy settings](https://learn.microsoft.com/intune/device-security/compliance/overview#compliance-policy-settings) · [Corporate identifiers and ownership](https://learn.microsoft.com/intune/device-enrollment/add-corporate-identifiers) · [Device cleanup rules](https://learn.microsoft.com/intune/governance/configure-cleanup-rules) · [Device soft delete (preview)](https://learn.microsoft.com/entra/identity/devices/concept-soft-delete-devices) · [Create device limit restrictions](https://learn.microsoft.com/intune/device-enrollment/create-device-limit-restrictions) · [Intune and Entra device limits](https://learn.microsoft.com/intune/device-enrollment/limits-intune-entra) · [Create device platform restrictions](https://learn.microsoft.com/intune/device-enrollment/create-platform-restrictions) · [Device enrollment managers](https://learn.microsoft.com/intune/device-enrollment/setup-enrollment-manager)

Exercise: [2.1 – Limit enrollment per user and platform](../Exercises/EXERCISE_02_1_limit-enrollment-per-user-and-platform.html)

## Lesson 2.2 – Delegated administration with RBAC

- **Entra roles** such as Intune Administrator apply to the entire tenant. **Intune roles** apply only inside Intune and can be narrowed.
- An Intune role assignment combines three things: **admin groups** (who receives the role), **scope groups** (which users and devices they may target) and **scope tags** (which objects they may see). Both scope groups and scope tags have to match.
- Built-in Intune roles are read-only. Duplicate one and edit the copy to adjust permissions.
- Some settings require an Entra role whatever Intune role you hold. Device limit restrictions, for example, can only be created with the Entra role Intune Administrator; every Intune role sees them read-only.

Sources: [RBAC with Microsoft Intune](https://learn.microsoft.com/intune/fundamentals/role-based-access-control/overview) · [Scope tags](https://learn.microsoft.com/intune/fundamentals/role-based-access-control/scope-tags)

Exercise: [2.2 – Delegate Windows policy rights with scope tags](../Exercises/EXERCISE_02_2_delegate-windows-policy-rights-with-scope-tags.html)

## Lesson 2.3 – Cloud-native join and SSO

| | Entra registered | Entra joined | Entra hybrid joined |
|---|---|---|---|
| Usual device | Personal device | New corporate device | Domain-joined device you already own |
| Windows sign-in with | Local or Microsoft account | Entra account | AD account |
| In this course | – | CL3, CL4 | CL1, CL2 |

- Entra joined devices sign in without a domain controller. With line of sight to a DC they still receive Kerberos tickets for on-premises resources – that is the `\\dc1\LabFiles` test in Exercise 2.3.
- Entra join is for new or reinstalled devices. Hybrid join brings the existing domain-joined estate into Entra ID and needs line of sight to a DC. A hybrid joined device only becomes Entra joined through a reset.
- The **MDM user scope** (All, Some or None) defines who is enrolled automatically when a device joins Entra ID; Windows Autopilot depends on it as well. Without a license that includes Intune and Entra ID P1, automatic enrollment doesn't happen. A new scope isn't active everywhere at once: a device joined too early may complete the Entra join and never start the Intune enrollment.
- **Disable MDM enrollment when adding work or school account** (Automatic Enrollment, preview) suppresses the "Allow my organization to manage my device" prompt that appears when a user adds a work account in Microsoft Edge or in an app such as Teams. Entra join and Autopilot are unaffected. *Trainer recommendation:* **Yes** in production; the lab leaves it at **No**.
- MFA at enrollment is enforced with Conditional Access on the resource **Microsoft Intune Enrollment**. New tenants don't have it out of the box: an admin creates its service principal (app ID `d4ebce55-015a-49b5-a083-c84d1797ae8c`) with PowerShell or Graph.
- After a **password** sign-in, an Entra joined device receives Kerberos tickets for on-premises resources. After a **Windows Hello for Business** sign-in, it needs cloud Kerberos trust for that, which the course covers later.
- Windows Information Protection (WIP) has been removed, starting with Windows 11, version 24H2.
- Windows Hello for Business asks for a 6-digit PIN by default. In a Hyper-V VM, set Hello up in the basic console rather than an enhanced session.

Sources: [Microsoft Entra device identity](https://learn.microsoft.com/entra/identity/devices/overview) · [Entra joined vs. hybrid joined](https://learn.microsoft.com/intune/solutions/cloud-native-endpoints/entra-join-types) · [Windows automatic enrollment](https://learn.microsoft.com/intune/device-enrollment/windows/enable-automatic-mdm) · [MFA for enrollment](https://learn.microsoft.com/intune/device-enrollment/configure-multifactor-authentication) · [Cloud Kerberos trust](https://learn.microsoft.com/windows/security/identity-protection/hello-for-business/deploy/hybrid-cloud-kerberos-trust) · [Deprecated Windows features (WIP)](https://learn.microsoft.com/windows/whats-new/deprecated-features) · [Windows Hello for Business at enrollment](https://learn.microsoft.com/intune/device-security/identity-protection/configure-tenant-wide-policy)

Exercise: [2.3 – Entra join CL3 and test single sign-on](../Exercises/EXERCISE_02_3_entra-join-cl3-and-test-single-sign-on.html)

## Lesson 2.4 – Hybrid join for existing domain clients

The chain, link by link:

1. The Entra Connect wizard writes a **service connection point (SCP)** into AD, which tells domain-joined devices which tenant to join.
2. The client reads the SCP and writes a key to its own computer object (`userCertificate`). The scheduled task **Automatic-Device-Join** fires at each user sign-in and once an hour.
3. The next sync carries the computer to Entra ID, where it shows **Pending** until the client finishes the registration.
4. The client completes the join and receives a PRT for the signed-in user.
5. The GPO **Enable automatic MDM enrollment using default Azure AD credentials** creates the EnterpriseMgmt task, which enrolls the device in Intune.

- Stuck on **Pending**? Run the Automatic-Device-Join task, or `dsregcmd /join` from an elevated prompt.
- `dsregcmd /status` reports `AzureAdJoined`, `DomainJoined` and the PRT. For a failed join, the "Diagnostic Data" section names the phase and the error code.
- Event logs: the join lands under Applications and Services Logs → Microsoft → Windows → **User Device Registration** → Admin. The MDM enrollment lands under **DeviceManagement-Enterprise-Diagnostics-Provider** → Admin, where event 75 means success and 76 failure.
- Select **User Credential** in the GPO. **Device Credential** is supported only for co-management and for Azure Virtual Desktop multi-session hosts.
- On hybrid devices, a GPO and Intune can configure the same setting. The GPO wins by default; the MDM setting **ControlPolicyConflict/MDMWinsOverGP** flips that. *Trainer recommendation:* give every setting a single owner – mixed ownership makes troubleshooting painful.

Sources: [Configure hybrid join](https://learn.microsoft.com/entra/identity/devices/how-to-hybrid-join) · [How device registration works](https://learn.microsoft.com/entra/identity/devices/device-registration-how-it-works) · [Troubleshoot hybrid joined devices](https://learn.microsoft.com/entra/identity/devices/troubleshoot-hybrid-join-windows-current) · [Enroll Windows devices by Group Policy](https://learn.microsoft.com/windows/client-management/enroll-a-windows-10-device-automatically-using-group-policy) · [Diagnose MDM enrollment](https://learn.microsoft.com/windows/client-management/mdm-diagnose-enrollment)

Exercise: [2.4 – Bring CL1 and CL2 to hybrid join](../Exercises/EXERCISE_02_4_bring-cl1-and-cl2-to-hybrid-join.html)

## Lesson 2.5 – ConfigMgr and Intune side by side

- A client running the Configuration Manager agent shows MDM **Microsoft Configuration Manager** in Entra ID and compliance **ConfigMgr** in Intune. Intune policies don't reach it until workloads move.
- **Cloud attach** is configured in the Configuration Manager console under Administration → Cloud Services → Cloud Attach. With the defaults, eligible clients enroll into co-management while every workload stays with Configuration Manager.
- Each workload (compliance, device configuration, apps and others) belongs to exactly one side. Move them one at a time with the sliders on `CoMgmtSettingsProd`, or to a pilot collection first.
- In class, the wizard only succeeded when the signing-in admin held an Intune license.
- Right after tenant attach, a device can appear twice in Intune. The two records merge on their own.

Sources: [Enable cloud attach](https://learn.microsoft.com/intune/configmgr/cloud-attach/enable) · [Co-management workloads](https://learn.microsoft.com/intune/configmgr/comanage/workloads)

Exercise: [2.5 – Cloud attach ConfigMgr and hand workloads to Intune](../Exercises/EXERCISE_02_5_cloud-attach-configmgr-and-hand-workloads-to-intune.html)

## Lesson 2.6 – Delivering Windows settings

**Profiles and CSPs**

- Whatever you configure for Windows in Intune arrives on the device as a **CSP** setting. Templates, the settings catalog and custom OMA-URI are just different editors for the same thing.
- The CSP path sets the scope: `./Device/...` targets the device, `./User/...` the signed-in user – regardless of whether the profile is assigned to a user group or a device group.
- Start with the **settings catalog**. Fall back to a template only when the catalog lacks the setting, and to custom OMA-URI only when neither has it. Copy OMA-URIs from the CSP reference; they are case-sensitive.
- The **properties catalog** gathers hardware inventory; expect the data within 24 hours.
- Intune doesn't settle conflicts between two configuration profiles. The setting reports **Conflict**, and resolving it is up to you.
- Devices check in roughly every 8 hours, more often right after enrollment. A manual sync or a restart is quicker than waiting.
- *Trainer recommendation:* Intune keeps no version history and no recycle bin for policies. Record who changed what and why in the description, and back up your policies (IntuneManagement, listed below, does this).
- *Trainer recommendation:* name profiles with a fixed pattern of platform, ownership, type and purpose, such as `Win CO SC OneDrive Settings`.

**Groups and assignment filters**

- Groups define **who** receives a policy. Assignment filters narrow that **at check-in** using device properties such as ownership, OS version or join type – no waiting for dynamic group membership.
- A tenant holds up to 200 filters.
- Don't cross user and device groups between include and exclude. Exclude users from user assignments and devices from device assignments, or use a filter.
- Exclusions based on dynamic groups are risky: while membership is still being calculated, a device can briefly fall outside the exclusion.

Sources: [Create a device profile](https://learn.microsoft.com/intune/device-configuration/create-device-profile) · [Settings catalog](https://learn.microsoft.com/intune/device-configuration/settings-catalog/) · [Policy refresh intervals and conflicts](https://learn.microsoft.com/intune/device-configuration/troubleshoot-device-profiles) · [Reboot CSP](https://learn.microsoft.com/windows/client-management/mdm/reboot-csp) · [Configuration service provider reference](https://learn.microsoft.com/windows/client-management/mdm/) · [Assignment filters](https://learn.microsoft.com/intune/fundamentals/filters/overview) · [Filter properties](https://learn.microsoft.com/intune/fundamentals/filters/ref-device-properties) · [Filters and exclusions: recommendations](https://learn.microsoft.com/intune/fundamentals/filters/performance-recommendations)

Exercise: [2.6 – Deliver settings with profiles and filters](../Exercises/EXERCISE_02_6_deliver-settings-with-profiles-and-filters.html)

## Lesson 2.7 – From Group Policy to Intune

- Group Policy analytics takes a GPO report (XML) and shows for each setting whether an MDM counterpart exists.
- **Migrate** turns the supported settings into a settings catalog policy. Keep it unassigned until you have reviewed it.
- Group Policy preferences and firewall rules aren't migrated. Firewall rules go into an Endpoint security policy.
- *Trainer recommendation:* resist a one-to-one migration. Use the report to decide what is still needed; many old settings have lost their purpose.

Sources: [Group Policy analytics](https://learn.microsoft.com/intune/device-configuration/import-group-policy-analytics) · [Migrate to the settings catalog](https://learn.microsoft.com/intune/device-configuration/migrate-group-policy)

Exercise: [2.7 – Move GPOs to the settings catalog](../Exercises/EXERCISE_02_7_move-gpos-to-the-settings-catalog.html)

## Baselines and tools

- [Microsoft Intune – What's new](https://learn.microsoft.com/intune/fundamentals/whats-new): Intune changes quickly, so check it at least every two weeks.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks): hardening guidance, including for Intune.
- [OpenIntuneBaseline](https://github.com/SkipToTheEndpoint/OpenIntuneBaseline) (community): baseline policies ready to import.
- [IntuneManagement](https://github.com/Micke-K/IntuneManagement) (community): back up, export and import Intune policies – Intune itself keeps no versions.
- [awesomeintune.com](https://awesomeintune.com) (community): curated Intune tools and blogs.
- [intunesettings.app](https://intunesettings.app) (community): search across all settings catalog settings.

## Your exercises today

1. Exercise 2.1: limited devices per user and the allowed iOS/iPadOS versions with enrollment restrictions.
2. Exercise 2.2: gave `Cloud Users` the Policy and Profile Manager role for Windows devices.
3. Exercise 2.3: joined CL3 to Entra ID from OOBE and tested single sign-on to cloud and on-premises resources.
4. Exercise 2.4: hybrid joined CL1 and CL2, enrolled them in Intune and checked both steps in the event logs.
5. Exercise 2.5: cloud attached Configuration Manager and moved every workload to Intune.
6. Exercise 2.6: deployed a template, a custom OMA-URI, and settings and properties catalog profiles with assignment filters.
7. Exercise 2.7: analyzed a GPO with Group Policy analytics and migrated it.

## Coming up on Day 3 – Windows ready for work

Store and Win32 apps, scripts and remediations, Windows Update, CL4 with Windows Autopilot, and an optional macOS lesson.
