---
redirect_from:
  - /Instructions/Notes/DAY_05_notes.html
title: 'Day 5 summary – Managing iOS devices'
---

# Day 5 summary – Managing iOS devices

> This page recaps the five lessons of Day 5 in the order of the slides, with the sources behind each statement. It is not a transcript. Points labeled "trainer recommendation" come from field experience, not from Microsoft documentation. Apple sources are named as such. "Lab observation" marks something the trainer saw in a lab tenant that Microsoft doesn't document.

## At a glance

- iPhone and iPad offer four paths: app protection only (no enrollment), account-driven user enrollment, device enrollment and automated device enrollment (ADE). Shared iPad and shared device mode are options of corporate enrollment, not enrollment types of their own.
- Every Apple device depends on the Apple MDM push certificate (APNs). Renew it yearly with **Renew** and the same Apple Account. Missing the 30-day grace period, or creating a new certificate, forces every Apple device to enroll again.
- Supervised equals ADE. Many restrictions and most DDM software update settings need a supervised device.
- Apple software updates are moving to declarative device management (DDM). Settings (deferral, automatic actions, beta) need iOS/iPadOS 18; enforcement (target version and deadline) needs iOS/iPadOS 17.
- App protection policies guard data inside the app on every enrollment type, even without enrollment. On iOS they are the answer to "private account inside a managed app".
- Synced passkeys have been generally available in Microsoft Entra ID since March 2026. Passkeys in Microsoft Authenticator remain device-bound.

## Lesson 5.1 – Apple enrollment paths and the push certificate

**Four paths**

| Path | Ownership | What the organization controls | Wipe |
|---|---|---|---|
| App protection only (MAM-WE) | Personal | Data in Microsoft and other protected apps | Selective wipe of app data |
| Account-driven user enrollment | Personal | Managed Apple account volume, Wi-Fi, VPN, certificates, managed apps | No – retire only |
| Device enrollment (web-based) | Personal or corporate | The device, not supervised | Yes |
| Automated device enrollment (ADE) | Corporate | The device, supervised | Yes |

- **Account-driven user enrollment** requires **managed Apple accounts** and a **service discovery file** on your web server at `https://<domain>/.well-known/com.apple.remotemanagement` (JSON, no file extension). Authenticator handles the just-in-time registration. Federating Apple Business with Microsoft Entra ID is **best practice**, not a prerequisite; with federation you don't have to create managed Apple accounts one at a time.
- **iOS/iPadOS 27.2:** if Microsoft Authenticator is already on the device, account-driven user enrollment may show a **Remove Existing App** screen. Users should select **Skip**, not **Remove App**, because removing Authenticator can delete stored accounts and MFA information. Cover this in the onboarding guide and brief the help desk.
- **Web-based device enrollment** runs on the Company Portal website rather than in the Company Portal app, uses just-in-time registration and needs no managed Apple account. It requires iOS/iPadOS 15 or later.
- User-based enrollment can leave the choice to the user: **Determine based on user choice**.
- App protection policies apply on every path. Apple's data separation in user enrollment doesn't reach inside Microsoft apps.
- In the admin center, the platform filter is named **Apple Mobile** (iOS/iPadOS, tvOS, visionOS).

**Apple MDM push certificate**

- It is valid for **365 days**, followed by a **30-day grace period** for renewal.
- Renew with **Renew** in the Apple Push Certificates Portal and the **same Apple Account**. **Create a Certificate** produces a new certificate, and then every Apple device has to enroll again – exactly as if the grace period had run out.
- Trainer recommendations: use a company Apple Account, never a private one; make sure several people can reach its mailbox; set calendar reminders; renew the APNs certificate, the ADE token and the VPP token on one day each year.

**Apple Business and automated device enrollment**

- **Apple Business**, announced by Apple in March 2026, unifies Apple Business Manager, Business Essentials and Business Connect and brings built-in device management for small companies. It works alongside a third-party MDM such as Intune. Registration needs a D-U-N-S number and a verification call; allow about a week (trainer experience).
- **Enrollment program token (ADE token):** in Intune open Enrollment program tokens and download the public key → in Apple Business add an MDM server with that key → download the server token → upload it to Intune. It is valid for a year; when it expires, only the sync with Apple Business stops.
- Devices reach Apple Business through the reseller (organization ID) or through **Apple Configurator** (on a Mac, or Apple Configurator for iPhone on iOS 16 or later). Apple Configurator for iPhone pairs by scanning a pattern on the other device with the camera, not by NFC. Manually added devices have a **30-day provisional period** during which the user can remove management.
- Used devices that their previous owner didn't release from their Apple Business can't be added.
- **Enrollment policies** take over from the old enrollment profiles; the portal notes that profiles are no longer updated. A policy bundles user affinity, userless, Shared iPad and Microsoft Entra shared device mode, **Setup Assistant with modern authentication**, **Locked enrollment**, a device name template, the Setup Assistant panes and a static device group (**enrollment time grouping**).
- A device receives one policy. Changes reach only devices that enroll (again); existing devices need a reset.
- **Enrollment notifications** can send an email or a push notification once enrollment is done.

**Shared iPad or shared device mode**

| | Shared iPad | Microsoft Entra shared device mode |
|---|---|---|
| Devices | iPad only (iPadOS 13.4+, 32 GB or more) | iPhone and iPad |
| Sign-in with | Managed Apple account (federation required) or a temporary guest session | Microsoft Entra account in apps that support shared device mode |
| Enrollment | ADE, Shared iPad in the enrollment policy | ADE without user affinity + Enterprise SSO plug-in + Authenticator |
| Sign-out | Each user's data stays in its own partition | Signing out of one app signs out of all supporting apps |
| Conditional Access, app protection | Not supported | Supported |

- With federation, the managed Apple account is created automatically at the user's first sign-in on a Shared iPad.
- Shared iPad allows **temporary sessions** (guest, no account) by default.
- Don't mix shared device mode and Shared iPad.

Sources: [iOS/iPadOS enrollment guide](https://learn.microsoft.com/intune/device-enrollment/apple/guide-ios-ipados) · [Account-driven user enrollment](https://learn.microsoft.com/intune/device-enrollment/apple/setup-account-driven-user#prerequisites) · [Get an Apple MDM push certificate](https://learn.microsoft.com/intune/device-enrollment/apple/create-mdm-push-certificate#renew-apple-mdm-push-certificate) · [Set up automated device enrollment](https://learn.microsoft.com/intune/device-enrollment/apple/setup-automated-ios) · [Enrollment time grouping](https://learn.microsoft.com/intune/device-enrollment/setup-time-grouping) · [Introducing Apple Business (Apple Newsroom)](https://www.apple.com/de/newsroom/2026/03/introducing-apple-business/) · [Add devices using Apple Configurator (Apple)](https://support.apple.com/guide/apple-business-manager/add-devices-using-apple-configurator-axm200a54d59/web) · [Built-in device management alongside a third-party MDM (Apple Platform Deployment)](https://support.apple.com/guide/deployment/dep5a7629d2f/web) · [Shared device solutions for iOS/iPadOS](https://learn.microsoft.com/intune/device-enrollment/apple/shared-device-solutions-ios#compare-solutions) · [Shared iPad](https://learn.microsoft.com/intune/device-enrollment/apple/shared-ipad) · [Frontline workers on iOS/iPadOS](https://learn.microsoft.com/intune/solutions/frontline-worker/ios-ipados#shared-ipad-vs-microsoft-entra-shared-device-mode)

Exercise: [5.1 – Connect Intune to Apple with the push certificate](../Exercises/EXERCISE_05_1_connect-intune-to-apple-with-the-push-certificate.html) (optional)

## Lesson 5.2 – Configuring and checking iOS/iPadOS

**Restrictions**

- The **Device restrictions** template receives no new settings anymore; those go into the settings catalog. Exercise 5.2 still uses the template on purpose, because it groups settings by enrollment type (all enrollment types / device enrollment and ADE / ADE only).
- Settings that keep corporate data away from private apps: **Block viewing corporate documents in unmanaged apps**, **Allow unmanaged apps to read from managed contacts accounts** (so the Phone app shows Outlook contacts) and **Allow copy/paste to be affected by managed open-in**.
- A dynamic group for Apple mobile devices must include **iOS or iPadOS** in its rule, because iPads report iPadOS.
- In Intune, **supervised** means ADE.

**Software updates with DDM** (settings catalog → Declarative Device Management)

- **Software Update Settings** (deferral, automatic actions, beta, notifications): iOS/iPadOS **18** or later. Deferral, automatic actions and beta enrollment work only on **supervised** devices.
- **Software Update Enforcement Specific** (target version, build, local date and time): iOS/iPadOS **17** or later.
- A deferral hides an update for 1–90 days; it doesn't install anything. Compare this with the Windows deadlines from Day 3.
- DDM software update settings take precedence over the deferral in device restrictions.
- The portal no longer offers to create the legacy MDM update policies (lab observation). Apple has deprecated MDM-based software updates.
- Apple developer documentation for DDM: [Declarative management data model](https://developer.apple.com/documentation/devicemanagement/leveraging-the-declarative-management-data-model-to-scale-devices) · [SoftwareUpdateSettings](https://developer.apple.com/documentation/devicemanagement/softwareupdatesettings) · [SoftwareUpdateEnforcementSpecific](https://developer.apple.com/documentation/devicemanagement/softwareupdateenforcementspecific) · [PasscodeSettings](https://developer.apple.com/documentation/devicemanagement/passcodesettings) · [AppManaged](https://developer.apple.com/documentation/devicemanagement/appmanaged) · [Setting definitions (YAML, GitHub)](https://github.com/apple/device-management) · [Intro to declarative device management (Apple Platform Deployment)](https://support.apple.com/guide/deployment/depb1bab77f8/web) · [Install and enforce software updates (Apple Platform Deployment)](https://support.apple.com/guide/deployment/depd30715cbb/web)
- The CIS benchmark for iOS (IG1–IG3) and Microsoft's iOS security configuration examples can be scripted with Graph the same way as in Exercise 4.6.

**Compliance**

- iOS compliance: **Jailbroken devices = Block**, a minimum OS version, **Require a password**, and mark the device noncompliant immediately. **Restricted apps** flags the device as noncompliant when a listed app is installed.

Sources: [Apple settings catalog reference](https://learn.microsoft.com/intune/device-configuration/settings-catalog/ref-apple-settings) · [Update policies for Apple devices](https://learn.microsoft.com/intune/device-updates/apple/) · [Deprecated MDM update policies](https://learn.microsoft.com/intune/device-updates/apple/deprecated-mdm-policies-ios)

Exercise: [5.2 – Prepare iOS restrictions, updates and compliance](../Exercises/EXERCISE_05_2_prepare-ios-restrictions-updates-and-compliance.html)

## Lesson 5.3 – Apps for iPhone and iPad

- **iOS store app:** for personal devices, installed by the user with their own Apple Account. The store country in the app link can break installations (trainer experience).
- **Apps and Books (VPP):** buy or obtain apps in Apple Business, assign them to a location, and sync them to Intune with the **Apple VPP token** (Tenant administration → Connectors and tokens). Device licensing needs no Apple Account on the device; user licensing does. New assignments default to device licensing. The token is valid for a year, and expiry stops the sync.
- VPP token with **Management type DDM:** iOS/iPadOS 18 or later, only **Required** and **Uninstall** assignments, and no app configuration policies yet. Don't re-upload an existing token as DDM if it has Available assignments – those would be lost.
- **Per-app VPN** is configured in the app assignment and needs a VPN profile. iOS starts the VPN automatically when the app opens. Android Enterprise supports per-app VPN as well (Cisco, F5, Pulse, Microsoft Tunnel and others), but opening the app doesn't start the VPN there; that takes always-on VPN. On Windows, per-app VPN sits in the VPN profile.
- **App configuration:** Outlook comes with a configuration designer; most other apps need the keys from their vendor. For Teams, the notification keys (`com.microsoft.teams.chat.notifications.IntuneMAMOnly` and the channel/other variants, value `1`) go into a **Managed apps** configuration policy together with the app protection setting **Org data notifications = Block org data**. Managed apps policies are assigned to users and work on enrolled and unenrolled devices alike.
- Intune can't distribute your own PDFs or e-books; e-books come through Apps and Books.

Sources: [App configuration overview](https://learn.microsoft.com/intune/app-management/configuration/overview#apps-that-support-app-configuration) · [Manage Apple VPP apps](https://learn.microsoft.com/intune/app-management/deployment/manage-vpp-apple) · [Microsoft Tunnel – VPN profile](https://learn.microsoft.com/intune/device-security/microsoft-tunnel/install#create-a-vpn-profile) · [Android Enterprise VPN settings](https://learn.microsoft.com/intune/device-configuration/templates/ref-vpn-settings-android-enterprise) · [Configure Teams for iOS and Android](https://learn.microsoft.com/intune/app-management/configuration/configure-teams-mobile)

Exercise: [5.3 – Deploy Teams with an app configuration](../Exercises/EXERCISE_05_3_deploy-teams-with-an-app-configuration.html)

## Lesson 5.4 – App protection with and without enrollment

- Two kinds of leak need two different tools. A private mail app next to the managed Outlook is handled by managed open-in (device restrictions). A private account inside the managed Outlook can only be handled by app protection (multi-identity).
- All apps from the same publisher share one **app PIN**. Defaults: 5 PIN attempts, offline grace period of 1440 minutes (block access) and 90 days (wipe data).
- **App PIN when device PIN is set = Not required** skips the app PIN only on **enrolled** devices that have the Company Portal and the `IntuneMAMUPN` app configuration (Intune SDK 7.0.1 or later). Unenrolled devices still ask for the app PIN.
- When paste is blocked, the app shows "Your organization's data cannot be pasted here." (lab observation).
- Trainer recommendation: protect apps on every iOS device, enrolled or not.

Sources: [iOS app protection settings](https://learn.microsoft.com/intune/app-management/protection/ref-settings-ios)

Exercise: [5.4 – Protect data inside Microsoft apps](../Exercises/EXERCISE_05_4_protect-data-inside-microsoft-apps.html)

## Lesson 5.5 – Going passwordless

- `aka.ms/mfasetup` opens **Security info**. Add Microsoft Authenticator there; **Enable phone sign-in** registers the device and switches on passwordless sign-in with number matching.
- **Passkeys in Microsoft Authenticator are device-bound** and don't sync. The phone needs Android 14 or iOS 17 or later, and the passkey profile in Microsoft Entra ID has to allow Authenticator. Device registration isn't required for the passkey.
- **Synced passkeys** (iCloud Keychain, Google Password Manager and third-party providers such as 1Password or Bitwarden) have been generally available in Microsoft Entra ID since March 2026 and are controlled through passkey profiles.
- Signing in on another computer with the passkey on a phone (cross-device) needs Bluetooth on both sides. Without Bluetooth – as on the lab VMs – Windows falls back to a USB security key.
- A passkey is tied to the sign-in domain (relying party), which is what makes it phishing-resistant.
- Authenticator can hold accounts from several tenants; guest accounts can't use phone sign-in.
- On Windows, a **Microsoft Entra passkey on Windows** keeps a device-bound passkey in the local Windows Hello container, and the device doesn't have to be joined or registered. It complements Windows Hello for Business rather than replacing it.

Sources: [Synced passkeys](https://learn.microsoft.com/entra/identity/authentication/how-to-synced-passkeys) · [What's new in Microsoft Entra, March 2026](https://learn.microsoft.com/entra/fundamentals/whats-new#march-2026) · [Passkeys in Microsoft Authenticator](https://learn.microsoft.com/entra/identity/authentication/how-to-enable-authenticator-passkey) · [Microsoft Entra passkey on Windows](https://learn.microsoft.com/entra/identity/authentication/how-to-authentication-entra-passkeys-on-windows)

Exercise: [5.5 – Sign in with a passkey instead of a password](../Exercises/EXERCISE_05_5_sign-in-with-a-passkey-instead-of-a-password.html)
