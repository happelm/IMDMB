---
redirect_from:
  - /Instructions/Labs/LAB_05_4_app-protection-for-microsoft-apps.html
title: 'Exercise 5.4 – Protect data inside Microsoft apps'
lab:
    title: 'Exercise 5.4 – Protect data inside Microsoft apps'
    module: 'Day 5 – Managing iOS devices'
---

# Exercise 5.4 – Protect data inside Microsoft apps

**Estimated time:** 30 minutes, plus 20 minutes for the optional test on your own iPhone

**Goal:** Use an app protection policy to keep company data safe inside the Microsoft apps – whether the device is enrolled or not.

## Create the policy

1. In the Intune admin center, go to Apps → iOS/iPadOS → Protection → Create policy → **iOS/iPadOS** and create the policy `iOS App Protection for MS Core Apps`. Under Apps, choose **Core Microsoft apps** and open the list to see which apps it contains.
2. Under Data protection, set:

   | Setting | Value |
   |---|---|
   | Backup org data to iTunes and iCloud backups | Block |
   | Send org data to other apps | Policy managed apps |
   | Save copies of org data | Block |
   | Receive data from other apps | All apps |
   | Restrict cut, copy, and paste between other apps | Policy managed apps with paste in |
   | Encrypt org data | Require |
   | Org data notifications | Block org data |

3. Under Access requirements, set **PIN for access** to Require and **App PIN when device PIN is set** to Not required.
4. Under Conditional launch, keep the defaults: max PIN attempts **5** → Reset PIN, offline grace period **1440** minutes → Block access, **90** days → Wipe data, jailbroken devices → Block access.
5. Create the policy with no assignment. Go through the remaining data protection settings with the trainer – printing, third-party keyboards, web content transfer to Microsoft Edge.

### Checkpoint

- [ ] `iOS App Protection for MS Core Apps` exists with the settings above

## Optional: test on your own iPhone

Entirely up to you – your iPhone stays unenrolled, only the work account in Outlook is protected, and you remove it at the end.

6. Assign `iOS App Protection for MS Core Apps` to `Cloud Users`.
7. In the Entra admin center, open Conditional Access → `CA-001 Office 365 Only for Intune Enrolled Devices` → Conditions → Device platforms, include **Any device** and exclude **iOS**. Then create `CA-002 Office 365 App Protection for iOS` with users `Cloud Users`, target resource **Office 365**, condition device platforms **iOS**, grant **Require app protection policy** and state **On**.
8. On your iPhone, install Microsoft Outlook and Microsoft Authenticator from the App Store and add the account User2 in Outlook. Outlook asks to be restarted and then asks for an app PIN.
9. Copy some text from a mail and paste it into the Notes app. You get *Your organization's data cannot be pasted here.*
10. Remove the account from Outlook, and uninstall Outlook if you have no use for it.

### Checkpoint (optional part)

- [ ] For User2, Outlook asks for an app PIN
- [ ] Pasting into Notes is blocked
- [ ] The account is gone from your iPhone again

### Good to know

- **When the app PIN is skipped:** **App PIN when device PIN is set = Not required** skips it only on enrolled devices with the Company Portal and the `IntuneMAMUPN` app configuration. Your unenrolled iPhone always asks for the app PIN.
- **Shared PIN:** apps from the same publisher share one app PIN – once Outlook has it, Teams doesn't ask again.
- **Where it fits:** app protection needs no enrollment. That makes it the only protection on BYOD devices without MDM – and the second layer on enrolled devices for a private account inside a managed app (trainer recommendation: always use it on iOS).

**Background:** On enrolled devices, managed open-in separates managed from unmanaged apps. App protection separates work from private accounts within the same app.
