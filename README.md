# IMDMB – Intune Modern Device Management Intensiv Bundle

Lab instructions for the five-day Masterclass Intune Modern Device Management Intensiv Bundle: three days Windows, one day Android, one day iOS/iPadOS.

- **Read online:** <https://happelm.github.io/IMDMB/>
- **Day summaries:** a recap of each course day with sources – [jump to the list](#day-summaries)

> **Auf Deutsch lesen:** Öffne <a href="https://translate.google.com/?sl=auto&amp;tl=de&amp;op=websites" target="_blank" rel="noopener">Google Translate</a>, füge unter **Websites** die Adresse `https://happelm.github.io/IMDMB/` ein und bestätige – die Lab-Anleitung erscheint dann übersetzt. Befehle, Pfade und Menünamen kopierst Du besser aus der englischen Originalseite, weil die Übersetzung sie verändern kann.

> [!IMPORTANT]
> **Online participants (Remote Labs) – copy and paste:** in the remote lab, copy with **Ctrl+Shift+Alt+C** and paste with **Ctrl+Shift+Alt+V**. The normal Ctrl+C / Ctrl+V don't work between your computer and the lab.
>
> **Keyboard:** the remote lab translates the keyboard layout twice. When a Windows VM asks for the keyboard layout, choose **English (US)** – also at a German keyboard. If `@` or `-` still don't type, open the on-screen keyboard (`osk`, at OOBE with **Shift+F10**). Details in Exercise 2.3.

> **Before the course:** Create a new Google account (@gmail.com) at home and keep its sign-in at hand. You need it on Day 4 to connect your tenant to Managed Google Play. Don't use your work account or your main private account.

## Exercises

### Day 1 – Identity first

Lab tenant and licenses, custom domain and DNS records, hybrid identity with Microsoft Entra Connect Sync, dynamic groups, Company Portal.

**Day summary:** [Day 1 – Identity first](Instructions/Summaries/DAY_01_summary.md)

| Exercise | Title | Time |
|---|---|---|
| 1.1 | [Launch and secure your lab tenant](Instructions/Exercises/EXERCISE_01_1_launch-and-secure-your-lab-tenant.md) | 30 min |
| 1.2 | [Verify your domain and create the DNS records](Instructions/Exercises/EXERCISE_01_2_verify-your-domain-and-create-the-dns-records.md) | 30 min |
| 1.3 | [Synchronize AD users with Connect Sync](Instructions/Exercises/EXERCISE_01_3_synchronize-ad-users-with-connect-sync.md) | 45 min |
| 1.4 | [Build device groups and brand the Company Portal](Instructions/Exercises/EXERCISE_01_4_build-device-groups-and-brand-the-company-portal.md) | 30 min |

### Day 2 – Managing Windows devices

Enrollment restrictions, roles and permissions, Entra join and single sign-on, Microsoft Entra hybrid join by GPO, co-management with Configuration Manager, configuration profiles, assignment filters and CSPs, Group Policy analytics.

**Day summary:** [Day 2 – Managing Windows devices](Instructions/Summaries/DAY_02_summary.md)

| Exercise | Title | Time |
|---|---|---|
| 2.1 | [Limit enrollment per user and platform](Instructions/Exercises/EXERCISE_02_1_limit-enrollment-per-user-and-platform.md) | 15 min |
| 2.2 | [Delegate Windows policy rights with scope tags](Instructions/Exercises/EXERCISE_02_2_delegate-windows-policy-rights-with-scope-tags.md) | 15 min |
| 2.3 | [Entra join CL3 and test single sign-on](Instructions/Exercises/EXERCISE_02_3_entra-join-cl3-and-test-single-sign-on.md) | 45 min |
| 2.4 | [Bring CL1 and CL2 to hybrid join](Instructions/Exercises/EXERCISE_02_4_bring-cl1-and-cl2-to-hybrid-join.md) | 60 min |
| 2.5 | [Cloud attach ConfigMgr and hand workloads to Intune](Instructions/Exercises/EXERCISE_02_5_cloud-attach-configmgr-and-hand-workloads-to-intune.md) | 30 min |
| 2.6 | [Deliver settings with profiles and filters](Instructions/Exercises/EXERCISE_02_6_deliver-settings-with-profiles-and-filters.md) | 60 min |
| 2.7 | [Move GPOs to the settings catalog](Instructions/Exercises/EXERCISE_02_7_move-gpos-to-the-settings-catalog.md) | 30 min |

### Day 3 – Windows ready for work

Store, Microsoft 365, web link, MSI and Win32 apps, Windows Update rings, feature and driver updates, Windows Autopilot, device actions (talk), endpoint security with antivirus, attack surface reduction, BitLocker, Windows LAPS and Endpoint Privilege Management, optional macOS lesson (trainer demo).

**Day summary:** [Day 3 – Windows ready for work](Instructions/Summaries/DAY_03_summary.md)

| Exercise | Title | Time |
|---|---|---|
| 3.1 | [Add and assign one app of each type](Instructions/Exercises/EXERCISE_03_1_add-and-assign-one-app-of-each-type.md) | 60 min |
| 3.2 | [Ship CMTrace as a Win32 app](Instructions/Exercises/EXERCISE_03_2_ship-cmtrace-as-a-win32-app.md) | 30 min |
| 3.3 | [Build update rings and steer feature and driver updates](Instructions/Exercises/EXERCISE_03_3_build-update-rings-and-steer-feature-and-driver-updates.md) | 45 min |
| 3.4 | [Provision CL4 with Windows Autopilot](Instructions/Exercises/EXERCISE_03_4_provision-cl4-with-windows-autopilot.md) | 75 min |
| 3.5 | [Harden Windows with endpoint security policies](Instructions/Exercises/EXERCISE_03_5_harden-windows-with-endpoint-security-policies.md) (draft) | 40 min |
| 3.6 | [Rotate the local admin password with Windows LAPS](Instructions/Exercises/EXERCISE_03_6_rotate-the-local-admin-password-with-windows-laps.md) (draft) | 30 min |
| 3.7 | [Elevate as a standard user with EPM](Instructions/Exercises/EXERCISE_03_7_elevate-as-a-standard-user-with-epm.md) (draft) | 45 min |

### Joining on Day 4

If you join the course on Day 4 (Android and iOS/iPadOS only), you work in a cloud-only tenant: no custom domain, no Entra Connect Sync and no Windows clients. Prepare it before Exercise 4.1, then follow the Day 4 and Day 5 labs as written.

1. Do [Exercise 1.1 – Launch and secure your lab tenant](Instructions/Exercises/EXERCISE_01_1_launch-and-secure-your-lab-tenant.md), but **don't delete any demo users** – you use two of them.
2. Microsoft 365 admin center → Users → Active users: pick two licensed demo users. They take the place of User1 and User2 in all labs. Reset their passwords so you know them.
3. Entra admin center → Groups → New group: security group `Cloud Users`, membership type **Assigned**, members = your two demo users. The labs assign to this group by name.
4. Do step 2 of [Exercise 1.4](Instructions/Exercises/EXERCISE_01_4_build-device-groups-and-brand-the-company-portal.md): the dynamic device group `All Android Devices`.

Then skip or change these steps:

| Exercise | What to do |
|---|---|
| [4.4 Block noncompliant Windows clients](Instructions/Exercises/EXERCISE_04_4_block-noncompliant-windows-clients.md) | Skip it – you have no enrolled Windows clients. Follow it on your neighbor's screen. |
| [4.5 Re-enroll the test device as fully managed](Instructions/Exercises/EXERCISE_04_5_re-enroll-the-test-device-as-fully-managed.md), step 14 | Import the contacts in Outlook on the web in an InPrivate window on your lab host instead of CL3. |
| [5.5 Sign in with a passkey instead of a password](Instructions/Exercises/EXERCISE_05_5_sign-in-with-a-passkey-instead-of-a-password.md), steps 2 and 5 | Use an InPrivate window in Microsoft Edge on your lab host instead of CL3. |

Your user names end in `onmicrosoft.com` instead of a custom domain – that doesn't change any step.

### Day 4 – Android and compliance

Managed Google Play, personally owned work profile with web enrollment, compliance and Conditional Access, configuration, certificates and apps, one Windows compliance policy, fully managed devices with enrollment time grouping.

**Day summary:** [Day 4 – Android and compliance](Instructions/Summaries/DAY_04_summary.md)

| Exercise | Title | Time |
|---|---|---|
| 4.1 | [Link your tenant to Managed Google Play](Instructions/Exercises/EXERCISE_04_1_link-your-tenant-to-managed-google-play.md) | 20 min |
| 4.2 | [Enroll a personal Android device through Outlook](Instructions/Exercises/EXERCISE_04_2_enroll-a-personal-android-device-through-outlook.md) | 75 min |
| 4.3 | [Lock down and equip the work profile](Instructions/Exercises/EXERCISE_04_3_lock-down-and-equip-the-work-profile.md) | 45 min |
| 4.4 | [Block noncompliant Windows clients](Instructions/Exercises/EXERCISE_04_4_block-noncompliant-windows-clients.md) | 30 min |
| 4.5 | [Re-enroll the test device as fully managed](Instructions/Exercises/EXERCISE_04_5_re-enroll-the-test-device-as-fully-managed.md) | 120 min |
| 4.6 | [Script the Android level 1 baseline with Graph](Instructions/Exercises/EXERCISE_04_6_script-the-android-level-1-baseline-with-graph.md) (if time permits) | 20 min |

### Day 5 – Managing iOS devices

Apple MDM push certificate, configuration and compliance without a device, apps, app protection (optional test on your own iPhone without enrollment), passwordless sign-in and passkeys. Automated device enrollment, Shared iPad and shared device mode are a trainer demo.

**Day summary:** [Day 5 – Managing iOS devices](Instructions/Summaries/DAY_05_summary.md)

| Exercise | Title | Time |
|---|---|---|
| 5.1 | [Connect Intune to Apple with the push certificate](Instructions/Exercises/EXERCISE_05_1_connect-intune-to-apple-with-the-push-certificate.md) (optional) | 15 min |
| 5.2 | [Prepare iOS restrictions, updates and compliance](Instructions/Exercises/EXERCISE_05_2_prepare-ios-restrictions-updates-and-compliance.md) | 30 min |
| 5.3 | [Deploy Teams with an app configuration](Instructions/Exercises/EXERCISE_05_3_deploy-teams-with-an-app-configuration.md) | 25 min |
| 5.4 | [Protect data inside Microsoft apps](Instructions/Exercises/EXERCISE_05_4_protect-data-inside-microsoft-apps.md) | 30 min |
| 5.5 | [Sign in with a passkey instead of a password](Instructions/Exercises/EXERCISE_05_5_sign-in-with-a-passkey-instead-of-a-password.md) | 20 min |

### Day summaries

A recap of each day, lesson by lesson, with sources – for after the course.

| Day | Summary |
|---|---|
| 1 | [Identity first](Instructions/Summaries/DAY_01_summary.md) |
| 2 | [Managing Windows devices](Instructions/Summaries/DAY_02_summary.md) |
| 3 | [Windows ready for work](Instructions/Summaries/DAY_03_summary.md) |
| 4 | [Android and compliance](Instructions/Summaries/DAY_04_summary.md) |
| 5 | [Managing iOS devices](Instructions/Summaries/DAY_05_summary.md) |

### Appendix

[Log map, join types, collecting logs](Instructions/Appendix.md)

## About this guide

> **Status:** All labs have been tested in this course, except those marked (draft).

Each lab lists its goal, the steps at task level (not every click) and a checkpoint you confirm before moving on. The Windows labs build on each other – work through them in order and do not reset your VMs between days.

- **Steps** say what to do and where. Menu paths use → between levels.
- **Checkpoint** items are the definition of done. If one fails, tell the trainer before you continue.
- **Notes** explain what to expect and where it typically goes wrong.

### Your lab pod

One pod and one Microsoft 365 tenant per participant – nothing is shared, you are Global Administrator of your own tenant.

| System | Role | State at the start |
|---|---|---|
| DC1 | AD DS and DNS, domain `training.flane` | `OU=Cloud` is the sync scope (User1, User2, CL1, CL2) |
| SRV1 | Windows Server, domain joined | Becomes your Microsoft Entra Connect Sync server on Day 1 |
| PKI | One-tier Enterprise CA (Hyper-V VM on your lab host) | Switched off – not needed. Its root certificate is already distributed in `training.flane` through AD (Exercise 2.6, 5.2) |
| SCCM | Configuration Manager (Hyper-V VM on your lab host) | CL1 and CL2 have the ConfigMgr client |
| CL1 | Windows 11, domain joined | Signs in automatically as User1 – hybrid joined on Day 2 |
| CL2 | Windows 11, domain joined | Signs in automatically as User2 – hybrid joined on Day 2 |
| CL3 | Windows 11, no domain | In OOBE – you join it to Entra ID on Day 2 |
| CL4 | Windows 11, no domain | In OOBE – you deploy it with Windows Autopilot on Day 3 |
| Tenant | Microsoft 365 E5 (GoDeploy, 20 licenses) | You launch it in Exercise 1.1; it expires after two weeks |

On Day 4 you get an Android test device from the trainer. Day 5 needs no iPhone – if you want, you can test app protection on your own iPhone without enrolling it. An Apple Account is only needed for the optional Exercise 5.1.

### Accounts

| Account | Where | Used for |
|---|---|---|
| TRAINING\Administrator | DC1, SRV1 | Domain administration, Entra Connect Sync setup |
| User1 | Synced from `OU=Cloud` | CL1, CL3, Android and iOS labs |
| User2 | Synced from `OU=Cloud` | CL2, CL4, COPE and app protection labs |
| Tenant admin | Your tenant | Microsoft 365 admin center, Entra admin center, Intune admin center |

Passwords are on the pod card from the trainer.

### Tools

- Lab files: the trainer gives you a link to the course share; copy its `Scripts` folder to `C:\Scripts` on your vLab host. Later the lab files come as a ZIP download from this repository.
- Online participants open the vLab host with the link from the Remote Labs Services portal (`https://portal.remotelabs.io/`); in the classroom you sit in front of your lab host. Work on your lab host, never on your own notebook. Use Remote Desktop Connection Manager on the lab host to reach the VMs. If one client misbehaves, continue on the other one and tell the trainer.
- CMTrace for all .log files – Intune Management Extension logs in `C:\ProgramData\Microsoft\IntuneManagementExtension\Logs`
- Microsoft 365 admin center: admin.cloud.microsoft · Intune admin center: intune.microsoft.com · Entra admin center: entra.microsoft.com
- Scripts used in the labs: [Labfiles folder in this repository](Labfiles)

## Known issues and feedback

Known issues, workarounds and corrections are tracked in the [Issues](https://github.com/happelm/IMDMB/issues) tab. If something in a lab does not work as described, check the open issues first, then open a new one with the lab number and the step.
