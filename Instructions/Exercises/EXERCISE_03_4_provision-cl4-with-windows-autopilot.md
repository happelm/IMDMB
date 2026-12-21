---
redirect_from:
  - /Instructions/Labs/LAB_03_4_deploy-cl4-with-autopilot.html
title: 'Exercise 3.4 – Provision CL4 with Windows Autopilot'
lab:
    title: 'Exercise 3.4 – Provision CL4 with Windows Autopilot'
    module: 'Day 3 – Windows ready for work'
---

# Exercise 3.4 – Provision CL4 with Windows Autopilot

**Estimated time:** 75 minutes

**Goal:** Upload the hardware hash of CL4 straight from OOBE, give it a user-driven Entra join profile and deploy CL4 as User2.

> [!IMPORTANT]
> **Online participants (Remote Labs) – keyboard layout:** the remote lab session converts the keyboard layout twice. Characters such as `@`, `-`, `$`, `;` or `"` may land on odd keys – which matters for the PowerShell lines in **Upload the hardware hash** and for signing in as User2 in **Deploy CL4**.
>
> **A character comes out wrong?** Press **Shift+F10** (it works on every OOBE screen), type `osk` and press Enter. The on-screen keyboard opens, and you click the characters you need. On a Mac, go for the on-screen keyboard from the start.

## Upload the hardware hash

1. Start CL4 in Hyper-V Manager. On the first OOBE screen, press **Shift+F10** and type `powershell`.
2. On the vLab host, open `C:\Scripts\GetAP.ps1` in Notepad and copy the lines. In CL4, run `notepad` and paste them with the Hyper-V menu **Clipboard → Type clipboard text**. From there, copy them into PowerShell – the prompt has to start with `PS`.

   > ⌨ **Online participants:** look over the lines in Notepad before running them. Correct any wrong `-`, `$`, `;` or `"` with the on-screen keyboard (`osk`).

   ```powershell
   Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
   Install-Script -Name Get-WindowsAutopilotInfoCommunity -Force
   $env:Path += ";C:\Program Files\WindowsPowerShell\Scripts"
   Get-WindowsAutopilotInfoCommunity -Online
   ```

3. Sign in with your tenant admin and accept the permission request for Microsoft Graph PowerShell. Should Windows offer to register the device or let your organization manage it, choose **No, sign in to this app only** – a registered device breaks the Entra join during Autopilot later on. Wait for **1 device imported**, which takes one to four minutes. Should the sign-in time out, run the last command once more.
4. Still in the same PowerShell window, read the serial number of CL4:

   ```powershell
   (Get-CimInstance -ClassName Win32_BIOS).SerialNumber
   ```

5. In the Intune admin center, go to Devices → Enrollment → Windows → Windows Autopilot → **Devices** and refresh until the device with this serial number appears (manufacturer Microsoft Corporation, model Virtual Machine). Open it, set **Device name** to `CL4` and save.
6. Close PowerShell and **Turn off** CL4 in Hyper-V Manager. CL4 remains in OOBE.

## Prepare the profile

7. Under Windows Autopilot → **Deployment profiles**, create a Windows PC profile named `Windows Autopilot POC`:

   | Setting | Value |
   |---|---|
   | Convert all targeted devices to Autopilot | No |
   | Deployment mode | User-Driven |
   | Join to Microsoft Entra ID as | Microsoft Entra joined |
   | Microsoft Software License Terms | Hide |
   | Privacy settings | Hide |
   | Hide change account options | Hide |
   | User account type | Standard |
   | Allow pre-provisioned deployment | No |
   | Language (Region) | German (Germany) |
   | Automatically configure keyboard | Yes |
   | Apply device name template | No |

   Leave it unassigned for now.
8. In the Entra admin center under Devices, the Autopilot object of CL4 already exists (name = serial number, Microsoft Entra joined, no MDM). Under Groups → New group, create the security group `All Autopilot Devices` with membership type **Assigned** and this device as member.
9. In `Windows Autopilot POC`, go to Assignments and include `All Autopilot Devices`. Then watch Windows Autopilot → Devices until the profile status of CL4 turns from **Not assigned** to **Assigned**, which takes about 5 minutes. **Sync** won't make it faster.
10. Go to Devices → Enrollment → Windows → **Enrollment Status Page**, open **Default** (all users and all devices) → Properties → Settings and select Edit:

   | Setting | Value |
   |---|---|
   | Show app and profile configuration progress | Yes |
   | Show an error when installation takes longer than specified number of minutes | 60 |
   | Install Windows quality updates (might restart the device) | No |
   | Block device use until all apps and profiles are installed | No |

## Deploy CL4

11. Once the profile reads **Assigned**, start CL4, sign in as User2 and follow the Enrollment Status Page through device preparation, device setup and account setup. The Windows Hello prompt can be skipped.

    > ⌨ **Online participants:** no `@` in the user name? **Shift+F10** → `osk` → Enter, and type it with the on-screen keyboard.

12. On CL4, run `hostname` and make sure the Intune Management Extension sits in `C:\Program Files (x86)\Microsoft Intune Management Extension`.

### Checkpoint

- [ ] Windows Autopilot devices lists CL4 with profile status **Assigned**
- [ ] OOBE skips region and keyboard and displays your company branding
- [ ] On CL4, `hostname` returns `CL4`
- [ ] The Entra admin center shows CL4 joined by User2 with MDM **Microsoft Intune**
- [ ] The Intune admin center shows CL4 with ownership **Corporate**, and OneDrive is signed in on CL4

### Good to know

- **Order matters:** the profile has to be **Assigned** before CL4 enters OOBE – otherwise CL4 goes through a normal OOBE.
- **Late apps:** the Company Portal and other apps for `All Windows 11 Devices` may only arrive after the first sign-in, because the dynamic group needs a while to pick up the new device.
- **Permissions for the upload:** uploading hardware hashes takes **Intune Administrator** or **Policy and Profile Manager** (or a custom role with the Enrollment programs permissions), plus consent for Microsoft Graph PowerShell.
- **Dynamic alternative:** rather than an assigned group, a dynamic device group can collect every Autopilot device:

```text
(device.devicePhysicalIDs -any (_ -startsWith "[ZTDid]"))
```

**Background:** Shift+F10 instead of audit mode keeps CL4 in OOBE, so it doesn't need a reset after the upload. In production you can disable Shift+F10 in OOBE (see the Day 3 notes).
