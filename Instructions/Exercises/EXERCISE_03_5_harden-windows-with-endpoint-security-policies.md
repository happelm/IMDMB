---
title: 'Exercise 3.5 – Harden Windows with endpoint security policies'
lab:
    title: 'Exercise 3.5 – Harden Windows with endpoint security policies'
    module: 'Day 3 – Windows ready for work'
---

# Exercise 3.5 – Harden Windows with endpoint security policies

**Estimated time:** 40 minutes

> **Draft:** This exercise is new and has not been run in this environment yet. If a step behaves differently, tell the trainer.

**Goal:** Protect your Windows clients with an antivirus and an attack surface reduction policy, confirm on CL3 that every value arrived, and check the BitLocker state that CL3 already has.

Every policy in this exercise starts in the Intune admin center under **Endpoint security**, platform **Windows**, and is assigned to `All Windows 11 Devices`. Create both policies first, then check CL3 once.

## Create the policies

1. Under Antivirus, select **Create Policy** → Windows → **Microsoft Defender Antivirus** and build the policy `Win ES Antivirus`:

   | Setting | Value |
   |---|---|
   | Allow Realtime Monitoring | **Allowed** |
   | Allow Behavior Monitoring | **Allowed** |
   | Allow Cloud Protection | **Allowed** |
   | Cloud Block Level | **High** |
   | Submit Samples Consent | **Send safe samples automatically** |
   | Excluded Paths | `C:\Source` |

2. Under Attack surface reduction, select **Create Policy** → Windows → **Attack Surface Reduction Rules** and build the policy `Win ES ASR Audit`. Set these two rules and leave every other rule **Not configured**:

   | Setting | Value |
   |---|---|
   | Block all Office applications from creating child processes | **Audit** |
   | Block credential stealing from the Windows local security authority subsystem | **Audit** |

## Check CL3

3. On CL3, select **Sync** under Settings → Accounts → Access work or school → your account → Info. In the Intune admin center, open each policy under Endpoint security and wait until **Device and user check-in status** shows **Succeeded** for CL3.
4. On CL3, read the Defender values in an elevated PowerShell:

   ```powershell
   Get-MpPreference | Select-Object DisableRealtimeMonitoring, DisableBehaviorMonitoring, MAPSReporting, CloudBlockLevel, SubmitSamplesConsent, ExclusionPath
   Get-MpPreference | Select-Object -ExpandProperty AttackSurfaceReductionRules_Ids
   Get-MpPreference | Select-Object -ExpandProperty AttackSurfaceReductionRules_Actions
   ```

   | Property | Expected |
   |---|---|
   | `DisableRealtimeMonitoring` | `False` |
   | `DisableBehaviorMonitoring` | `False` |
   | `CloudBlockLevel` | `2` (High) |
   | `ExclusionPath` | `C:\Source` |
   | `AttackSurfaceReductionRules_Ids` | `d4f940ab-401b-4efc-aadc-ad5f3c50688a` (Office child processes) and `9e6c4e1f-7d60-472f-ba1a-a39ef669e4b2` (LSASS) |
   | `AttackSurfaceReductionRules_Actions` | `2` for both (2 = Audit, 1 = Block, 6 = Warn) |

## BitLocker: check what is already there

CL3 encrypted its OS drive by itself when it joined Microsoft Entra ID (Windows device encryption). You don't deploy a BitLocker policy in this exercise: a policy deployed afterward doesn't change the encryption method of a drive that is already encrypted, and CL1 and CL2 must stay unencrypted for Exercise 4.4.

5. On CL3, in the elevated PowerShell:

   ```powershell
   manage-bde -status C:
   Get-BitLockerVolume -MountPoint C: | Select-Object MountPoint, VolumeStatus, EncryptionMethod, EncryptionPercentage, ProtectionStatus, KeyProtector
   ```

6. In the Intune admin center, go to Devices → Windows → CL3 → **Recovery keys**. The key ID shown there must match the ID of the `RecoveryPassword` protector on CL3.
7. Go to Devices → Monitor → **Encryption report**, find CL3 and open it. Read **Encryption readiness** and **Encryption status**.

## Optional: build a conflict and find it

8. Under Devices → Configuration → **Create** → **New policy**, platform **Windows 10 and later**, open the **Settings catalog** and build the profile `Win Conflict Test`: category **Defender** → **Cloud Block Level** = **High Plus**. Assign it to `All Windows 11 Devices`.
9. Sync CL3. Open the device status of `Win ES Antivirus` and of `Win Conflict Test`: both report **Conflict** for this setting. On CL3, run `Get-MpPreference | Select-Object CloudBlockLevel` and note which value the client really has.
10. Delete `Win Conflict Test` and sync CL3 again.

### Checkpoint

- [ ] `Win ES Antivirus` and `Win ES ASR Audit` show **Succeeded** for CL3
- [ ] On CL3, `ExclusionPath` is `C:\Source`, `CloudBlockLevel` is `2`, and both ASR rules have action `2`
- [ ] The OS drive of CL3 is **Fully Encrypted** with protection **On**, and the recovery key ID in Intune matches the client
- [ ] Optional: you saw the conflict in the policy status and removed it

### Good to know

- **Audit first:** ASR rules in **Block** break line-of-business apps that do exactly what the rule blocks. Run them in **Audit**, read the events in Event Viewer → Applications and Services Logs → Microsoft → Windows → Windows Defender → Operational (event ID **1122** = audit, **1121** = block), then switch rule by rule to **Block**. Without Defender for Endpoint, Event Viewer is the only place to see them; the ASR rules report in the Defender portal needs Defender for Endpoint Plan 2 or Defender for Business.
- **One owner per setting:** a setting configured in an endpoint security policy and again in a configuration profile is a conflict, and a conflicting setting isn't applied. Decide per setting which policy type owns it.
- **No BitLocker policy for CL1 and CL2:** Exercise 4.4 expects both to be noncompliant because BitLocker is missing.

**Background:** Endpoint security policies are focused groups of security settings for one job each – antivirus, attack surface reduction, disk encryption, firewall, account protection, endpoint detection and response. They are delivered like any other policy and land in the same CSPs, so `Get-MpPreference` shows the result no matter which policy type set it.

<!-- Ported from the tested endpoint security lab of the advanced course (2026-11-21), firewall script and trainer RDP policy left out (no toolbox, own tenant). -->
<!-- Sources: Learn – Settings for Microsoft Defender Antivirus policy in Microsoft Intune for Windows devices (Cloud block level High/High plus); Attack surface reduction rules reference (GUIDs, 0 off / 1 block / 2 audit / 6 warn, event 1121 block / 1122 audit); checked 2026-11-20. Test your ASR rules deployment (report needs MDE P2 or Defender for Business, otherwise Event Viewer only), checked 2026-12-14. -->
<!-- VERIFY: which value wins on the client in the conflict step (expected: neither change is applied, previous value stays) -->
