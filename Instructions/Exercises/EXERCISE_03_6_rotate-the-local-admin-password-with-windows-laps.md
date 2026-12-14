---
title: 'Exercise 3.6 – Rotate the local admin password with Windows LAPS'
lab:
    title: 'Exercise 3.6 – Rotate the local admin password with Windows LAPS'
    module: 'Day 3 – Windows ready for work'
---

# Exercise 3.6 – Rotate the local admin password with Windows LAPS

**Estimated time:** 30 minutes

> **Draft:** This exercise is new and has not been run in this environment yet. If a step behaves differently, tell the trainer.

**Goal:** Have Windows LAPS create and manage its own local administrator account on CL3, read the password in the Intune admin center, sign in with it and rotate it.

**Background:** The same local administrator password on every device is one of the easiest ways to move laterally in a network. On cloud-native devices the built-in Administrator is disabled, so classic LAPS has nothing to manage. Since Windows 11 24H2, **automatic account management** creates and manages the account for you.

## Turn on LAPS in Microsoft Entra ID

1. In the Entra admin center, go to Devices → **Device settings** and set **Enable Microsoft Entra Local Administrator Password Solution (LAPS)** to **Yes**. Save. Without this switch, Entra joined devices like CL3 can't back up their password.

## Create the policy

2. In the Intune admin center, go to Endpoint security → Account protection → **Create Policy** → Windows → **Local admin password solution (Windows LAPS)** and build the policy `Win LAPS`, assigned to `All Windows 11 Devices`:

   | Setting | Value |
   |---|---|
   | Backup Directory | **Backup the password to Azure AD only** (Microsoft Entra ID) |
   | Password Age Days | `7` |
   | Administrator Account Name | leave empty |
   | Password Complexity | **Passphrase (long words)** |
   | Passphrase Length | `6` |
   | Post Authentication Actions | **Reset the password and logoff the managed account** |
   | Post Authentication Reset Delay | `1` (hours) |
   | Automatic Account Management Enabled | **The target account will be automatically managed** |
   | Automatic Account Management Target | **Manage a new custom administrator account** |
   | Automatic Account Management Name Or Prefix | `LapsAdmin` |
   | Automatic Account Management Enable Account | **The target account will be enabled** |
   | Automatic Account Management Randomize Name | **The name of the target account will not use a random numeric suffix** |

   With an empty **Administrator Account Name** and automatic account management on, LAPS creates `LapsAdmin`, adds it to the local Administrators group and manages it. `7` days is the minimum password age when the backup goes to Microsoft Entra ID.

## Watch the client

3. Sync CL3. Rather than wait for the hourly cycle, process the LAPS policy right away in an elevated PowerShell on CL3, then look at the new account:

   ```powershell
   Invoke-LapsPolicyProcessing
   Get-LocalUser LapsAdmin | Select-Object Name, Enabled, PasswordLastSet
   net localgroup (Get-LocalGroup -SID S-1-5-32-544).Name
   ```

   The SID lookup finds the Administrators group in every Windows language (`Administratoren` on a German Windows).

4. Read the processing cycle in Event Viewer → Applications and Services Logs → Microsoft → Windows → **LAPS** → **Operational**, or in PowerShell:

   ```powershell
   Get-WinEvent -LogName 'Microsoft-Windows-LAPS/Operational' -MaxEvents 30 | Select-Object TimeCreated, Id, Message | Format-Table -Wrap
   ```

   | Event ID | Meaning |
   |---|---|
   | 10003 | Policy processing started |
   | 10022 | Current policy: backup directory, account name, age, complexity, length, post-authentication actions |
   | 10029 | New password stored in Microsoft Entra ID |
   | 10020 | Local account updated with the new password |
   | 10004 | Policy processing succeeded (10005 = failed, with an error code) |

## Read and use the password

5. In the Intune admin center on your vLab host, go to Devices → Windows → CL3 → **Local admin password** → **Show local administrator password**. Note the account name, the password, the last rotation and the next rotation.
6. Sign out of CL3. Sign in as **Other user** with `.\LapsAdmin` and the password from step 5: copy it in the admin center and type it into CL3 with the Hyper-V menu **Clipboard → Type clipboard text**. Open an elevated PowerShell – there is no UAC credential prompt, because you are a local administrator.
7. Still signed in as `LapsAdmin`, read the last LAPS events once more:

   ```powershell
   Get-WinEvent -LogName 'Microsoft-Windows-LAPS/Operational' -MaxEvents 10 | Select-Object TimeCreated, Id, Message | Format-Table -Wrap
   ```

   Event **10041**: LAPS noticed the sign-in of the managed account and scheduled the post-authentication action; the deadline is in the event text. Once the reset delay (1 hour) has passed, you see **10042** (grace period expired) and **10044** (password reset and actions done), and the account is signed out.

8. Sign out and sign in again as User1. In the Intune admin center, select CL3 → **Rotate local admin password**, sync CL3 and show the password again: it has changed.

## Optional: read the password with Graph

9. In the Entra admin center under Devices → All devices, open CL3 and copy its **Device ID**.
10. On the vLab host, in PowerShell, sign in with your tenant admin and read the credential. Replace `<DeviceId>` with the ID from step 9:

   ```powershell
   if (-not (Get-Module -ListAvailable Microsoft.Graph.Authentication)) { Install-Module Microsoft.Graph.Authentication -Scope CurrentUser -Force }
   Connect-MgGraph -Scopes Device.Read.All, DeviceLocalCredential.Read.All -NoWelcome
   $info = Invoke-MgGraphRequest -Method GET -OutputType PSObject -Uri "https://graph.microsoft.com/v1.0/directory/deviceLocalCredentials/<DeviceId>?`$select=credentials"
   $info.credentials | Select-Object accountName, backupDateTime, @{n='password';e={ [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($_.passwordBase64)) }}
   ```

   The response holds the current password and the older ones. `passwordBase64` is the password encoded as Base64.

### Checkpoint

- [ ] LAPS is enabled in the Entra device settings
- [ ] The local account `LapsAdmin` exists on CL3, is enabled and is a member of Administrators
- [ ] Events 10022 and 10029 in the LAPS log, and 10041 after the sign-in as `LapsAdmin`
- [ ] The sign-in as `.\LapsAdmin` works
- [ ] **Rotate local admin password** gave CL3 a new password
- [ ] Optional: the password from Graph matches the admin center

### Good to know

- **Passphrase:** six random long words are easy to read and to type – no special characters that land on another key when the keyboard layout is translated. Passphrases need Windows 11 24H2 or later; older devices need a password complexity setting instead.
- **Post-authentication actions:** a LAPS password that was used is a known password. The reset after the delay keeps it valid for one support case only.
- **Rotating is its own right:** the device action needs the Intune permissions Managed devices **Read**, Organization **Read** and Remote tasks **Rotate Local Admin Password**. Learn states that no Intune built-in role and not the Entra role Intune Administrator include the last one – in production, give your help desk a custom Intune role.
- **Reading the password is its own right:** `DeviceLocalCredential.ReadBasic.All` shows backup and rotation time, not the password. In Microsoft Entra ID, a role with `microsoft.directory/deviceLocalCredentials/password/read` is needed, for example Cloud Device Administrator.
- **One LAPS policy per device:** don't assign two LAPS policies to the same device, and don't assign LAPS to user groups. LAPS manages exactly one account per device, and conflicting policies stop the backup.
- **Before a retire or delete:** save the LAPS password – see Lesson 3.4 on device actions.

<!-- Ported from the tested LAPS lab of the advanced course (2026-11-21); Graph part moved to the vLab host, Get-LapsAADPassword dropped (LAPS module on the vLab host not guaranteed). -->
<!-- Sources: Learn – Configure policy settings for Windows LAPS (AutomaticAccountManagement*, 24H2+, PostAuthenticationActions reset + logoff, delay hours); Deploy Windows LAPS policy with Microsoft Intune (one policy per device, device groups); Use Windows LAPS event logs (10003/10004/10005, 10020, 10022, 10029, 10041/10042/10044); Windows LAPS passwords and passphrases (PasswordComplexity long words, PassphraseLength 3–10, 24H2+); deviceLocalCredentialInfo resource type (id = Entra deviceId); checked 2026-11-21. -->
<!-- VERIFY: passwordBase64 encoding – UTF8 vs Unicode; Graph docs sample decodes to plain text with UTF8 -->
<!-- Learn – Microsoft Intune support for Windows LAPS: Entra join needs LAPS enabled in Entra device settings; RBAC for rotate (no built-in role incl. Intune Administrator has Rotate Local Admin Password); checked 2026-12-14. -->
<!-- VERIFY: tenant admin (Global Administrator) can run Rotate local admin password without a custom role -->
<!-- VERIFY: vLab host can install Microsoft.Graph.Authentication from the PowerShell Gallery (Exercise 3.4 installs a script from there) -->
