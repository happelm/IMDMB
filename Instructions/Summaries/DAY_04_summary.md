---
redirect_from:
  - /Instructions/Notes/DAY_04_notes.html
title: 'Day 4 summary – Android and compliance'
---

# Day 4 summary – Android and compliance

> This page recaps the six lessons of Day 4 in the order of the slides, with the sources behind each statement. It is not a transcript. Points labeled "trainer recommendation" come from field experience, not from Microsoft documentation. Links labeled "community" lead to sources outside Microsoft; Samsung sources are named as such. "Lab observation" marks something the trainer saw in a lab tenant that Microsoft doesn't document.

## At a glance

- Nothing on Android Enterprise works before the Managed Google Play binding: every enrollment type and every Google Play app depends on it.
- The first boot fixes the enrollment type – personal work profile (BYOD), corporate-owned work profile (COPE), fully managed (COBO) or dedicated (COSU). Switching later takes a factory reset.
- Personally owned work profiles are moving to the Android Management API with web enrollment. Enabling web enrollment affects the whole tenant and can't be undone.
- Conditional Access is the engine of BYOD enrollment: Outlook stays blocked until the device is enrolled and compliant.
- Compliance reports, configuration enforces. **Reset passcode** only works on a passcode that a device configuration profile enforces.
- Enrollment time grouping drops corporate devices into a group during enrollment, so apps and policies arrive at once rather than up to 8 hours later.
- **Mark devices with no compliance policy assigned as Not compliant** closes the gap for devices that have no policy.

## Lesson 4.1 – Android Enterprise and Managed Google Play

**Enrollment types**

- **Device administrator** is deprecated and no longer offered for devices with Google Mobile Services. Use Android Enterprise.
- **Work profile (BYOD):** company apps and data sit in a separate profile with their own app instances – two Outlooks on one phone. **Retire** removes just that profile.
- **Corporate-owned:** COPE (work profile on a company device), COBO (fully managed, one user) and COSU (dedicated, kiosk). Intune manages all three through the Android Management API.
- Google's **Android Enterprise Recommended** list names devices that meet Google's requirements.
- Protecting data beyond device and app – labels, DLP – is Microsoft Purview's job, not Intune's.

**Managed Google Play binding**

- Microsoft recommends binding with a Microsoft Entra account. The course binds with a Gmail account because the Entra path fails in lab hoster tenants (lab observation).
- Once bound, Intune adds default apps such as Microsoft Intune, Intune Company Portal, Managed Home Screen and Microsoft Authenticator.
- To use a Google account again, first delete its old organization at `play.google.com/work` → Admin settings.

Sources: [Android enrollment guide](https://learn.microsoft.com/intune/device-enrollment/android/guide) · [Assignment filter properties (device administrator note)](https://learn.microsoft.com/intune/fundamentals/filters/ref-device-properties) · [Connect Intune to Managed Google Play](https://learn.microsoft.com/intune/device-enrollment/android/connect-managed-google-play)

Exercise: [4.1 – Link your tenant to Managed Google Play](../Exercises/EXERCISE_04_1_link-your-tenant-to-managed-google-play.html)

## Lesson 4.2 – Personal Android devices with a work profile

**Web enrollment and the Android Management API**

- Intune is moving personally owned work profiles off the Company Portal as custom device policy controller (DPC) and onto Google's **Android Management API** (AMAPI). The **Android Device Policy** app enforces the policies, and the **Microsoft Intune** app takes over from the Company Portal as the user-facing app.
- **Web enrollment** is enabled under Devices → Enrollment → Android → Personally owned devices with a work profile. The switch covers the whole tenant and **can't be turned back**, so try it in a test tenant first.
- Users begin web enrollment from a URL, or **Outlook or Teams** sends them there when Conditional Access demands enrollment.
- Hold off on web enrollment if passkeys are the only authentication method your tenant allows.
- Devices enrolled earlier move only through the **Move to Android Management API** configuration profile. They need Android 9 or later, and there is no way back. Follow them in Devices → Monitor → **Personal Devices on Android Management API**.
- After enrollment or migration, the work profile receives Microsoft Intune, Company Portal (for app management), Android Device Policy (hidden) and Microsoft Authenticator. Under AMAPI, users can't uninstall required apps.
- Wi-Fi profiles based on username and password drop the connection during migration – switch to certificate-based Wi-Fi beforehand.
- A QR code pointing to `aka.ms/enrollmyandroid` is only a link and decides nothing about who may enroll. Enrollment restrictions do that (trainer recommendation).

**Android compliance**

- **Password complexity** for personally owned work profiles (Android 12 and later): **Low** accepts repeating or ordered PINs such as `1234`; **Medium** needs at least 4 characters and rejects repeating and ordered PINs; **High** needs at least 8 characters (6 when alphabetic or alphanumeric).
- **Required password type** and **Minimum password length** are deprecated from Android 12 on – but only for personally owned work profiles. Fully managed, dedicated and COPE compliance still rely on them.
- By default, device and work profile share one lock. Requiring only the work profile password makes only the work profile ask for a PIN.

**Apps for the work profile**

- **Managed Google Play apps** are approved, synchronized and then assigned. Intune doesn't count licenses for them.
- The **Outlook app configuration** (Managed devices) fills in the account, limits Outlook to work accounts, saves contacts to the phone and grants the contacts permission automatically.
- Android app protection policies are covered on Day 5 together with iOS; they work the same way on both platforms.

Sources: [Android Management API for personally owned work profiles](https://learn.microsoft.com/intune/device-enrollment/android/android-management-api-overview) · [Set up personally owned work profile enrollment](https://learn.microsoft.com/intune/device-enrollment/android/setup-personal-work-profile) · [Android Enterprise compliance settings](https://learn.microsoft.com/intune/device-security/compliance/ref-android-enterprise-settings) · [Add Managed Google Play apps](https://learn.microsoft.com/intune/app-management/deployment/add-managed-google-play)

Exercise: [4.2 – Enroll a personal Android device through Outlook](../Exercises/EXERCISE_04_2_enroll-a-personal-android-device-through-outlook.html)

## Lesson 4.3 – Configuring the work profile

**Configuration profiles**

- Device restrictions have two sections: **Personally owned work profile** and **Fully managed, dedicated, and corporate-owned work profile**. Choose the matching one – a BYOD profile never reaches a COBO device, and vice versa.
- The Android Enterprise **settings catalog** exists but holds fewer settings than the templates. A setting missing in one may be in the other.
- **Factory reset protection emails** restrict who can set the device up again after a reset not started by the user to the listed Google accounts. Never configure them on lab phones.
- **Wi-Fi with WPA pre-shared key** on personally owned work profiles is supported according to Learn (Basic Wi-Fi type). A participant saw it fail on older devices, so test before relying on it.
- Known portal quirk: on new Android configuration profiles, the group assignment sometimes doesn't save. Recheck the assignment after saving (trainer observation).

**Device actions**

| Action | BYOD (work profile) | Fully managed |
|---|---|---|
| Retire | Removes only the work profile | – |
| Wipe | Not available | Factory reset |
| Locate device | Not available | Requires **Locate device = Allow** in device restrictions |
| Reset passcode | Work profile passcode | Work profile passcode (as listed on Learn) |

- **Reset passcode** needs the passcode to be enforced by a **device configuration profile**; a compliance policy alone isn't enough. The admin center shows the new passcode for 7 days. Dedicated and AOSP devices support only the device passcode reset.
- Lab observation: after **Retire** on a COPE device, the trainer's device couldn't enroll again.
- **Delete** removes the Intune object. The Entra device object often remains and has to be cleaned up (trainer observation).
- The fully managed phone in Exercise 4.5 offers **Wipe**; Retire on fully managed devices wasn't tested in class.

Sources: [Android Enterprise device restrictions](https://learn.microsoft.com/intune/device-configuration/templates/ref-device-restrictions-android-enterprise) · [Android Enterprise Wi-Fi settings](https://learn.microsoft.com/intune/device-configuration/templates/ref-wifi-settings-android-enterprise) · [Wi-Fi with a pre-shared key](https://learn.microsoft.com/intune/device-configuration/templates/create-wifi-preshared-key) · [Reset passcode](https://learn.microsoft.com/intune/device-management/actions/reset-passcode)

Exercise: [4.3 – Lock down and equip the work profile](../Exercises/EXERCISE_04_3_lock-down-and-equip-the-work-profile.html)

## Lesson 4.4 – Compliance as the access gate

- Conflicts: when two compliance policies check the same setting, the strictest value applies. When a compliance policy and a configuration profile set the same thing, the compliance policy wins.
- Tenant-wide **Compliance policy settings**: **Mark devices with no compliance policy assigned as** (default **Compliant**) and **Compliance status validity period** (default 30 days, range 1–120). Change the first to **Not compliant**.
- Windows: the password settings under System Security only affect local accounts. Entra ID and AD accounts take their password rules from Entra ID and AD.
- Windows: put settings that allow no grace (BitLocker) and settings that need time (security intelligence up to date) into separate policies with different actions for noncompliance (trainer recommendation). Notifications only make sense with a grace period.
- **Minimum OS version** never moves on its own – raise it yourself.

Sources: [Compliance and configuration conflicts](https://learn.microsoft.com/intune/device-configuration/troubleshoot-device-profiles#compliance-and-device-configuration-policies-that-conflict) · [Compliance overview](https://learn.microsoft.com/intune/device-security/compliance/overview) · [Windows compliance settings](https://learn.microsoft.com/intune/device-security/compliance/ref-windows-settings) · [Password settings and local accounts](https://learn.microsoft.com/intune/fundamentals/ref-policy-map-access-requirements#require-a-password)

Exercise: [4.4 – Block noncompliant Windows clients](../Exercises/EXERCISE_04_4_block-noncompliant-windows-clients.html)

## Lesson 4.5 – Corporate-owned Android: fully managed

**Enrollment**

- Corporate devices enroll with a **token** (20 digits or QR code), with **Knox Mobile Enrollment** (Samsung) or with **Google zero-touch**. The last two work much like Autopilot through a reseller. Knox Mobile Enrollment itself needs no license.
- On Samsung devices, drawing a **plus sign** on the welcome screen opens the Knox deployment screen (Bluetooth, NFC, Wi-Fi Direct or QR code) for Knox Mobile Enrollment through the Knox Deployment App. (Community: [vmlabblog.com](https://vmlabblog.com/2020/09/plus-sign-gesture-samsung-kda/))
- Tapping the welcome screen several times opens the QR reader. Scan the Intune QR code of the profile.
- A **device name template** for fully managed devices could be `{% raw %}{{DEVICETYPE}}-{{SERIALLAST4DIGITS}}{% endraw %}`. Further variables: `{% raw %}{{SERIAL}}{% endraw %}`, `{% raw %}{{ENROLLMENTDATETIME}}{% endraw %}`, `{% raw %}{{UPNPREFIX}}{% endraw %}`, `{% raw %}{{USERNAME}}{% endraw %}`, `{% raw %}{{RAND:x}}{% endraw %}`. Only new enrollments receive the name.
- **Enrollment time grouping:** one static Entra security group per enrollment profile, owned by the service principal **Intune Provisioning Client** (AppId `f1346770-5b25-470b-88bd-d5744ab7952c`, sometimes displayed as *Intune Autopilot ConfidentialClient*). It applies to new enrollments only and not to the staging token. Failures appear under Devices → Monitor → **Enrollment time grouping failures**. Without it, apps and policies can take up to 8 hours.
- **Assignment filters** on `deviceManagementType` tell the enrollment types apart: `Corporate-owned fully managed`, `Corporate-owned with work profile`, `Personally-owned work profile`, dedicated with or without Entra shared mode, AOSP. Filters on `enrollmentProfileName` break as soon as someone renames the profile (trainer recommendation).

**Updates and vendor settings**

- **System update** on corporate devices: device default, automatic, postponed (30 days) or maintenance window. **Freeze periods** block every system update for up to 90 days, and recurring freeze periods must be at least 60 days apart. (The 60/30 days mentioned in class don't match Learn – Learn wins.)
- **Firmware over the air (FOTA)** for Samsung (Knox E-FOTA) and Zebra (LifeGuard) are separate integrations.
- **OEMConfig** apps (Knox Service Plugin, Zebra and others) add vendor settings through an app configuration profile. The **Knox Platform for Enterprise Premium** license that the Knox Service Plugin needs for its premium features has been free since July 1, 2021; generate the key in the Knox Admin Portal. DualDAR and other special licenses remain paid.
- **Tethering and access to hotspots = Block** in the corporate-owned section of device restrictions switches off the hotspot – no Knox required.
- **Wallpaper from a URL:** in kiosk mode through the Managed Home Screen (**Set device wall paper** in the app configuration, also available in the device restrictions profile), or through **Configure custom wallpaper** for the Microsoft Launcher on fully managed devices.

**App types**

- **Line-of-business APK:** direct upload works only for fully managed and dedicated devices. COPE and BYOD need a private app in Managed Google Play whose package name is unique across Google Play.
- **Android Enterprise system app** enables an app that is preinstalled but hidden, such as the Samsung Gallery (`com.sec.android.gallery3d`). It supports only Required or Uninstall, can't coexist with the same app from Managed Google Play, and can't be edited afterward.

Sources: [Knox licenses (Samsung)](https://docs.samsungknox.com/admin/fundamentals/knox-licenses/) · [Set up fully managed enrollment](https://learn.microsoft.com/intune/device-enrollment/android/setup-fully-managed) · [Corporate enrollment methods](https://learn.microsoft.com/intune/device-enrollment/android/ref-corporate-methods) · [Knox Mobile Enrollment](https://learn.microsoft.com/intune/device-enrollment/android/setup-samsung-knox-mobile) · [Enrollment time grouping](https://learn.microsoft.com/intune/device-enrollment/setup-time-grouping) · [Assignment filter properties](https://learn.microsoft.com/intune/fundamentals/filters/ref-device-properties) · [Android software updates planning guide](https://learn.microsoft.com/intune/device-updates/android/planning-guide) · [FOTA](https://learn.microsoft.com/intune/device-updates/android/manage-fota) · [OEMConfig](https://learn.microsoft.com/intune/device-configuration/templates/configure-oemconfig-android) · [Knox Platform for Enterprise licenses (Samsung)](https://docs.samsungknox.com/admin/knox-platform-for-enterprise/before-you-begin/knox-platform-for-enterprise-licenses/) · [Knox release highlights July 2021 (Samsung)](https://samsungknox.com/en/blog/knox-release-highlights-july-2021) · [Managed Home Screen configuration](https://learn.microsoft.com/intune/app-management/configuration/configure-managed-home-screen) · [Add an Android LOB app](https://learn.microsoft.com/intune/app-management/deployment/add-lob-android) · [Android Enterprise system apps](https://learn.microsoft.com/intune/app-management/configuration/manage-system-apps-android)

Exercise: [4.5 – Re-enroll the test device as fully managed](../Exercises/EXERCISE_04_5_re-enroll-the-test-device-as-fully-managed.html)

## Lesson 4.6 – Baselines as code with Graph

This short lesson presents Microsoft's security configuration levels for Android Enterprise. If time allows, Exercise 4.6 creates the level 1 settings for fully managed devices with a Microsoft Graph script instead of clicking through the portal.

Exercise: [4.6 – Script the Android level 1 baseline with Graph](../Exercises/EXERCISE_04_6_script-the-android-level-1-baseline-with-graph.html)

## Before Day 5

> Leave the Android test device enrolled as it is. Day 5 ends with a passkey on the phone.
