---
redirect_from:
  - /Instructions/Labs/LAB_02_1_enrollment-restrictions.html
title: 'Exercise 2.1 – Limit enrollment per user and platform'
lab:
    title: 'Exercise 2.1 – Limit enrollment per user and platform'
    module: 'Day 2 – Managing Windows devices'
---

# Exercise 2.1 – Limit enrollment per user and platform

**Estimated time:** 15 minutes

**Goal:** Decide how many devices one user may enroll, and which iOS/iPadOS versions are allowed to enroll in the first place. Then switch on MDM auto-enrollment for Windows.

1. In the Intune admin center, go to Devices → Enrollment → **Device limit restriction** and select **Create restriction**. Name it `10 Devices for Cloud Users`, set the device limit to **10** and assign it to `Cloud Users`.
2. Back in the list of device limit restrictions, check the order: the new restriction is placed above the default restriction.
3. Still under Devices → Enrollment, open **Device platform restriction**, switch to the **iOS/iPadOS restrictions** tab and select **Create restriction**. Name it `iOS 26 for Cloud Users`, set MDM to **Allow** and the minimum version to `26.0`, and assign it to `Cloud Users`.
4. Go to Devices → Enrollment → Windows → **Automatic Enrollment** and set the **MDM user scope** to **All**. The MAM user scope stays at **None**, and the MDM URLs stay as they are. The same setting is also reachable in the Entra admin center → Entra ID → Mobility (MDM and MAM) → Microsoft Intune.

### Checkpoint

- [ ] `10 Devices for Cloud Users` sits at priority 1, with the default restriction at the bottom
- [ ] `Cloud Users` is the assignment of `iOS 26 for Cloud Users`
- [ ] The **MDM user scope** reads **All**

### Good to know

- **Range:** you can set the device limit anywhere from 1 to 15. The default restriction allows 5 devices in a normal tenant; the course tenant comes with 15.
- **Priority:** only the restriction with the highest priority applies, all others are ignored. Each new restriction lands directly above the default.
- **What doesn't count:** devices enrolled through GPO auto-enrollment, co-management, Windows Autopilot or a work account added in Windows Settings are not counted against the Intune device limit – so CL1, CL2 and CL4 never are. Entra ID keeps a separate device limit for joined and registered devices.

**Background:** A platform restriction keeps unsupported devices out before they enroll, which costs less than blocking them later with compliance.
