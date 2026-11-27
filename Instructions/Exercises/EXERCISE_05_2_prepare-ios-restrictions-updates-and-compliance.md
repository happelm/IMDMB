---
redirect_from:
  - /Instructions/Labs/LAB_05_2_ios-device-configuration-and-compliance.html
title: 'Exercise 5.2 – Prepare iOS restrictions, updates and compliance'
lab:
    title: 'Exercise 5.2 – Prepare iOS restrictions, updates and compliance'
    module: 'Day 5 – Managing iOS devices'
---

# Exercise 5.2 – Prepare iOS restrictions, updates and compliance

**Estimated time:** 30 minutes

**Goal:** Prepare a device restrictions profile, a declarative software update policy and a compliance policy for iOS/iPadOS. There is no device yet, so nothing gets assigned.

## Device restrictions

1. In the Intune admin center, go to Devices → Configuration → Create → New policy → **iOS/iPadOS** → Templates → **Device restrictions** and create the profile `iOS CO Device Restrictions`. Notice how the settings are grouped: for **all enrollment types**, for **device enrollment and automated device enrollment**, and for **automated device enrollment (supervised)** only.
2. Under App Store, Doc Viewing, Gaming, set:

   | Setting | Value |
   |---|---|
   | Block viewing corporate documents in unmanaged apps | Yes |
   | Allow unmanaged apps to read from managed contacts accounts | Yes |
   | Allow copy/paste to be affected by managed open-in | Yes |

   Create the profile with no assignment.

## Software updates with declarative device management

3. Under Configuration → Create → New policy → **iOS/iPadOS** → **Settings catalog**, create the profile `iOS CO Update Settings (SC)`. Choose Add settings → **Declarative Device Management (DDM)** → **Software Update Settings** and set:

   | Setting | Value |
   |---|---|
   | Deferrals → combined deferral period | 2 days |
   | Beta → Program enrollment | Always Off |
   | Automatic actions → Download, Install OS updates, Install security update | Always On |

   Create it with no assignment.

## Compliance

4. Under Devices → Compliance → Create policy → **iOS/iPadOS**, create the policy `iOS Basic Compliance`:

   | Setting | Value |
   |---|---|
   | Device Health → Jailbroken devices | Block |
   | System Security → Require a password to unlock mobile devices | Require |
   | System Security → Required password type | Numeric |
   | System Security → Minimum password length | 4 |
   | Actions for noncompliance → Mark device noncompliant | Immediately |

   Have a look at **Restricted apps** and **Minimum OS version**, then create it with no assignment.

### Checkpoint

- [ ] `iOS CO Device Restrictions`, `iOS CO Update Settings (SC)` and `iOS Basic Compliance` all exist
- [ ] You can point to one setting that requires a supervised (ADE) device

### Good to know

- **Template vs. settings catalog:** the device restrictions template no longer receives updates, and Microsoft recommends the settings catalog for new policies. The lab still uses the template because it shows the enrollment type each setting requires.
- **DDM requirements:** the DDM **Software Update Settings** require iOS/iPadOS 18 or later. **Deferrals**, **Automatic actions** and **Beta program enrollment** apply to supervised devices only, which means devices from automated device enrollment. Enforcing a target version with a deadline is a separate declaration and requires iOS/iPadOS 17 or later.
- **Deferral is not a deadline:** a deferral hides an update for the given number of days without installing it – the opposite of the Windows deadline from Day 3.
- **iPads count too:** an iOS device group has to include iPads as well, because they report iPadOS (trainer).

**Background:** Configuration enforces, compliance verifies. Since many iOS restrictions depend on the enrollment type, plan the enrollment before the policies.
