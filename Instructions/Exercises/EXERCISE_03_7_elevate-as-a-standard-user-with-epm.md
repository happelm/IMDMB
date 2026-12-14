---
title: 'Exercise 3.7 – Elevate as a standard user with EPM'
lab:
    title: 'Exercise 3.7 – Elevate as a standard user with EPM'
    module: 'Day 3 – Windows ready for work'
---

# Exercise 3.7 – Elevate as a standard user with EPM

**Estimated time:** 45 minutes

> **Draft:** This exercise is new and has not been run in this environment yet. If a step behaves differently, tell the trainer.

**Goal:** Let User2 – a standard user on CL3 – install Notepad++ through a file hash rule and change the network settings, and approve User2's support request for a file without a rule, all without local admin rights.

**Who is who:** User1 joined CL3 and is a local administrator there. User2 is a standard user on CL3. You approve requests as tenant admin in the Intune admin center on your vLab host.

## Prepare the file

1. On CL3, signed in as User1, download – don't install – the current **Notepad++ 64-bit installer** into `C:\Users\Public\Downloads`. Every user of the device can read this folder, so User2 finds the file later.

   ```powershell
   winget download --id Notepad++.Notepad++ --architecture x64 --installer-type nullsoft --download-directory C:\Users\Public\Downloads --accept-source-agreements --accept-package-agreements
   ```

   `winget download` saves the installer and its manifest (`.yaml`) and installs nothing. `--installer-type nullsoft` picks the EXE installer; without it, winget prefers the MSI. winget checks the installer against the SHA256 hash in the manifest.

2. Remove a possible download mark (Mark of the Web), then read the file name and the hash and keep both for the rule:

   ```powershell
   Get-ChildItem C:\Users\Public\Downloads -Filter Notepad++*.exe | Unblock-File
   Get-ChildItem C:\Users\Public\Downloads -Filter Notepad++*.exe | Get-FileHash -Algorithm SHA256 | Format-List Path, Hash
   ```

   `Unblock-File` removes the `Zone.Identifier` stream that Windows adds to downloaded files. The hash stays the same, because the stream isn't part of the file content.

## Create the policies

All three policies start in the Intune admin center under Endpoint security → Endpoint Privilege Management → **Policies** → **Create Policy** → Windows and are assigned to `All Windows 11 Devices`.

3. Build the **Windows elevation settings policy** `Win EPM Settings`:

   | Setting | Value |
   |---|---|
   | Endpoint Privilege Management | **Enabled** |
   | Send elevation data for reporting | **Yes** |
   | Reporting scope | **Diagnostic data and all endpoint elevations** |
   | Default elevation response | **Require support approval** |

4. Build the **Windows elevation rules policy** `Win EPM Rules` with one rule:

   | Setting | Value |
   |---|---|
   | Rule name | `Notepad++ installer` |
   | Elevation type | **User confirmed** |
   | Validation | **Business justification** |
   | Child process behavior | **Require rule to elevate** |
   | File name | the exact file name from step 2 (the end of `Path`), for example `Notepad++_8.9.9.1_Machine_X64_nullsoft_en-US.exe` |
   | File path | `C:\Users\Public\Downloads` |
   | Signature source | **Not configured** |
   | File hash | the SHA256 hash from step 2 |

5. Build the **Elevation system settings policy** `Win EPM System Settings` with one rule:

   | Setting | Value |
   |---|---|
   | Rule name | `Network settings` |
   | System setting | **Network settings** |
   | Elevation type | **User confirmed** |
   | Validation | **Business justification** |

   This rule lets a standard user change the IPv4, IPv6 and DNS server values of the network adapters – for example a static IP address at a site without DHCP – without any other admin rights. It works only together with the settings policy from step 3.

6. Sync CL3 and wait until all three policies show **Succeeded**. The EPM agent is installed only once the settings policy has arrived. Check it on CL3, as User1 in an elevated PowerShell:

   ```powershell
   Get-ChildItem 'C:\Program Files\Microsoft EPM Agent'
   Import-Module 'C:\Program Files\Microsoft EPM Agent\EpmTools\EpmCmdlets.dll'
   Get-Policies -PolicyType ElevationRules
   ```

   Your rule with file name and hash must be in the output.

## Elevate as User2

7. Sign out of CL3 and sign in as `User2@<your domain>` with the **password** in the **basic console** – close the enhanced session dialog, as in Exercise 2.6. If Windows Hello setup starts, close the MFA window. Make sure that User2 is a standard user:

   ```powershell
   whoami /groups | Select-String 'S-1-5-32-544'
   ```

   No output means User2 is not a member of Administrators.

8. Open `C:\Users\Public\Downloads`, right-click the Notepad++ installer → **Run with elevated access**, enter a business justification and install. No UAC credential prompt appears. Leave **Run Notepad++** checked on the last page: Notepad++ doesn't start. It is a child process of the elevated installer and has no rule of its own – that is **Require rule to elevate** at work.
9. Right-click `C:\Windows\regedit.exe` → **Run with elevated access**. There is no rule for it, so the default response applies: enter a reason and send the support request. Stay signed in as User2.
10. While the request waits, open the Company Portal → **Help & support** → **System settings** tile → **Edit settings**. Under **Endpoint Privilege Management - Network Settings**, select the adapter → **Edit** next to IPv4 → **Manual**. The fields already hold the current values from DHCP: leave them as they are, select **Save** and enter a business justification. `ipconfig /all` shows the same address, but DHCP is off now. Switch it back to **Automatic (DHCP)** the same way.

    Keeping the DHCP values keeps CL3 online – you see the elevation without breaking the lab network.

## Approve the request

11. In the Intune admin center on your vLab host, go to Endpoint security → Endpoint Privilege Management → **Elevation requests**. Open the request from CL3 and read file, publisher, device, user and justification. Select **Approve**, enter a reason and confirm with **Yes**.
12. Back on CL3 as User2, wait for the toast notification that the request was approved. It needs a device sync and can take a few minutes. Then right-click `regedit.exe` → **Run with elevated access** again: Registry Editor opens elevated.

    The approval is valid for this user, this file and this device for 24 hours from the moment you approved it.

13. Close Registry Editor. In the admin center, open the request under **Elevation requests** → **Revoke**. Wait a few minutes and sync CL3 – until the revoke has reached the device, regedit still elevates. Then try **Run with elevated access** on `regedit.exe` as User2 again: EPM asks for a business justification and sends a new support request.
14. Sign out User2 and sign in again as User1.

### Checkpoint

- [ ] `Get-Policies` on CL3 lists your Notepad++ rule
- [ ] User2 installed Notepad++ without admin rights
- [ ] User2 changed the IPv4 settings in the Company Portal and set them back to DHCP
- [ ] You approved the regedit request, and User2 ran regedit elevated
- [ ] After **Revoke** and a sync, regedit needs a new support request

### Good to know

- **Why not allow all child processes:** with **Allow all child processes to run elevated**, every process the installer starts runs elevated and EPM skips rule evaluation for it – deny rules included. The Notepad++ installer offers to start Notepad++ at the end; that Notepad++ would run as administrator, and its **Open** dialog could start other programs with the same rights.
- **Why a hash rule:** file name and path alone are weak – any user can rename a file. The hash proves it is exactly the file you checked. The trade-off: every new Notepad++ version needs a new hash. In production, combine the publisher certificate with product name and internal name instead.
- **Reports:** Endpoint Privilege Management → **Reports** → **Elevation report** lists every elevation with its justification, but it is processed only once every 24 hours. The **Elevation requests** tab is live.
- **Approving is its own right:** the Intune permission **Endpoint Privilege Management Elevation Requests** (view and modify). Policy authoring doesn't include it.
- **Revoke:** Learn still says an approval can't be cancelled before the 24 hours are over – the admin center already offers **Revoke** (observed in the lab).
- **License:** Endpoint Privilege Management is part of Microsoft 365 E5 since July 2026; other plans need the Intune Suite or the EPM add-on.

**Background:** Least privilege with exceptions per file instead of local admin rights for everyone. Everything without a rule goes through a support approval, and every elevation is reported.

<!-- Ported from the tested EPM lab of the advanced course (2026-11-21); standard user = User2 on CL3 (basic console, Exercise 2.6), approvals on the vLab host. -->
<!-- Sources: Learn – Managing elevation settings with EPM (Send elevation data for reporting, Reporting scope, Default elevation response); Creating elevation rules with EPM (child process behavior, file name/path weak, allow child processes skips rule evaluation); Support approved file elevations for EPM (Elevation requests, 24 h from approval, toast, RBAC Elevation Requests); EPM reports (24 h processing); Manage system settings with EPM (Network settings, Company Portal Help & support → System settings); checked 2026-11-21. Intune planning guide step 3 (E5 includes EPM from July 2026), checked 2026-12-09. -->
