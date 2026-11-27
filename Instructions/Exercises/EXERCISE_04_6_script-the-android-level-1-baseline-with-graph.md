---
redirect_from:
  - /Instructions/Labs/LAB_04_6_android-security-baseline-with-graph.html
title: 'Exercise 4.6 – Script the Android level 1 baseline with Graph'
lab:
    title: 'Exercise 4.6 – Script the Android level 1 baseline with Graph'
    module: 'Day 4 – Android and compliance'
---

# Exercise 4.6 – Script the Android level 1 baseline with Graph

**Estimated time:** 20 minutes (if time permits)

**Goal:** Build Microsoft's "fully managed basic security (level 1)" example with a single script rather than clicking through two policies, and verify that the script did what Learn describes.

**Background:** Microsoft publishes recommended Android Enterprise settings in three levels, with level 1 as the minimum for corporate-owned devices. A script built from that table can be repeated and reviewed – and an AI assistant writes most of it once you hand it the right sources.

1. Open the Learn page [Android Enterprise fully managed security configurations](https://learn.microsoft.com/intune/device-security/security-configurations/android-fully-managed) and study the two level 1 tables, **Device compliance** and **Device restrictions**.
2. On the vLab host, download `New-AndroidFMLevel1.ps1` from the [Labfiles](https://github.com/happelm/IMDMB/tree/main/Labfiles) folder to `C:\Scripts`. Open it in an editor and match every Learn setting to its line in the script – each setting carries a comment with its admin center name.
3. Still on the vLab host, run the script, sign in with your tenant admin and accept the permission request.

   ```powershell
   cd C:\Scripts
   PowerShell.exe -ExecutionPolicy Bypass -File .\New-AndroidFMLevel1.ps1
   ```

4. In the Intune admin center under Devices → Compliance, open `AE COBO ZT Level 1 Compliance` and hold its settings against the Learn table. Repeat with `AE COBO ZT Level 1 Device Restrictions` under Devices → Configuration. Neither is assigned yet.
5. Run the script once more. This time it skips both policies, since they exist already.

### Checkpoint

- [ ] `AE COBO ZT Level 1 Compliance` and `AE COBO ZT Level 1 Device Restrictions` exist, unassigned
- [ ] The admin center settings match the level 1 tables on Learn
- [ ] On the second run, both policies are skipped

### Good to know

- **Assignment:** by default the script assigns nothing. `-Assignment` assigns both new policies to `All Android Devices`, `-GroupName` to a group of your choice. They apply only to fully managed, dedicated and corporate-owned work profile devices – not to personal devices with a work profile.
- **Factory reset blocked:** the profile blocks **Factory reset** in the device settings. Assign it only once you no longer need to reset the test device by hand. A wipe from Intune keeps working.
- **Password settings on corporate devices:** compliance for fully managed and corporate-owned work profile devices still uses **Required password type** and **Minimum password length**. Their deprecation for Android 12 and later concerns personally owned work profiles, where **Password complexity** takes over.

**Why the password sits in both policies:** the device restrictions profile **enforces** the password – Android prompts the user to set one, and only this profile can wipe the device after 10 failed attempts. The compliance policy **checks** it and hands the result to Conditional Access. **Reset passcode** works only when a device restrictions profile requires the passcode.

<details markdown="1">
<summary>How the script was built with AI</summary>

A prompt along these lines gives an AI assistant everything it needs – the sources count for more than the wording:

```text
Write a Windows PowerShell 5.1 script that creates the "Fully managed basic security (level 1)"
example from https://learn.microsoft.com/intune/device-security/security-configurations/android-fully-managed
as one Intune compliance policy and one device restrictions profile.

- Use Invoke-MgGraphRequest from Microsoft.Graph.Authentication only, Graph beta.
- Resources: androidDeviceOwnerCompliancePolicy and androidDeviceOwnerGeneralDeviceConfiguration.
  Use only property names from their Graph reference pages.
- Map every setting of both level 1 tables and comment each property with its admin center name.
- The compliance policy needs scheduledActionsForRule with one block action, grace period 0.
- Skip a policy if one with the same name exists. Assign new policies only with an -Assignment switch.
- List settings you could not map instead of guessing.
```

Afterwards, review the result yourself: hold every property against the Graph reference and every value against the Learn table before running it in a tenant.

</details>
