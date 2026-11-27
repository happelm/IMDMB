---
redirect_from:
  - /Instructions/Labs/LAB_04_3_configure-the-byod-device.html
title: 'Exercise 4.3 – Lock down and equip the work profile'
lab:
    title: 'Exercise 4.3 – Lock down and equip the work profile'
    module: 'Day 4 – Android and compliance'
---

# Exercise 4.3 – Lock down and equip the work profile

**Estimated time:** 45 minutes

**Goal:** Restrict the work profile, deliver the Fastlane Training PKI root certificate, roll out Edge and LinkedIn, and examine the device from the admin's point of view.

## Device restrictions

1. In the Intune admin center, go to Devices → Android → Configuration → Create → Android Enterprise → Templates and pick **Device restrictions** from the section **Personally owned work profile** (not from the fully managed, dedicated and corporate-owned section). Create the profile `AE BY Device Restrictions`:

   | Setting | Value |
   |---|---|
   | Work profile settings → Work profile notifications while device locked | Block |
   | Prevent app installations from unknown sources in the personal profile | Block |

   Assign it to `All Android Devices`. Once saved, reopen the profile and confirm the group is still assigned (see Good to know).

## Trusted root certificate

2. On CL1 or CL2 (not CL3 or CL4), run `certlm.msc`, go to Trusted Root Certification Authorities → Certificates, double-click **Fastlane Training PKI** and choose Details → **Copy to File**. Keep **DER encoded binary X.509 (.CER)** as format and save it to the desktop as `FastlanePKI`.
3. Copy the file with Ctrl+C. In the Intune admin center, go to Configuration → Create → Android Enterprise → Templates → **Trusted certificate** (personally owned work profile) and create the profile `AE BY Fastlane PKI Root Certificate`. In the upload dialog, open **Downloads**, paste the file with Ctrl+V and open it.
4. Assign the profile to `All Android Devices` and check the group once more after saving. The phone then shows a notification that a certificate authority was installed.

## Apps

5. Under Apps → Android → Create → **Managed Google Play app**, pick **Microsoft Edge** and **LinkedIn** (a single Sync takes care of both). Assign **Microsoft Edge** as **Required** and **LinkedIn** as **Available for enrolled devices** to `Cloud Users`.
6. On the Android test device, Edge appears in the work profile with single sign-on, and LinkedIn is offered in the work profile's Play Store.

## Admin view

7. In the Intune admin center, open Devices → Android → your device. Check the device name, ownership, the OS entry and the discovered apps, then work through the device actions: which are greyed out on a personally owned work profile device?

### Checkpoint

- [ ] Your device reports **Succeeded** for `AE BY Device Restrictions` and `AE BY Fastlane PKI Root Certificate`
- [ ] The notification about the installed certificate authority appears on the phone
- [ ] Edge is installed in the work profile, and LinkedIn can be installed from the work profile's Play Store
- [ ] You can list the device actions a personal device doesn't offer

### Good to know

- **Lost group assignment:** the portal sometimes fails to save the group assignment on new Android configuration profiles. Reopen the profile and add the group, or create it without a group and assign it later. (Trainer observation, not documented on Learn.)
- **Copy and paste:** between the work and the personal profile, it is blocked by default already.
- **Retire instead of wipe:** **Wipe** is greyed out on a personal device. **Retire** removes only the work profile with its apps and data. IT never sees the serial number or the personal apps.
- **Reset passcode:** **Reset passcode** works only if a device configuration profile requires the passcode. Here, only the compliance policy requires the PIN, so a reset would fail.

**Background:** The work profile is the part of the phone that belongs to IT. You decide what happens inside it and how it interacts with the personal side – the personal profile itself stays out of reach.
