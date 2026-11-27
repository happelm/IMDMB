---
redirect_from:
  - /Instructions/Labs/LAB_02_3_join-cl3-to-entra-id.html
title: 'Exercise 2.3 – Entra join CL3 and test single sign-on'
lab:
    title: 'Exercise 2.3 – Entra join CL3 and test single sign-on'
    module: 'Day 2 – Managing Windows devices'
---

# Exercise 2.3 – Entra join CL3 and test single sign-on

**Estimated time:** 45 minutes

**Goal:** Switch on MDM auto-enrollment, join CL3 to Microsoft Entra ID as User1 straight from OOBE (no Autopilot), watch it arrive in Intune and try single sign-on to cloud and on-premises resources.

> [!IMPORTANT]
> **Online participants (Fast Lane Remote Labs) – keyboard layout:** the remote lab session converts the keyboard layout twice. On a German keyboard, pick **English (US)** when CL3 asks for the layout during OOBE – that is the only way to type characters such as `@` and `-`. Any other layout scatters them across odd keys (not simply the US positions).
>
> **Working from a Mac, or a character still missing?** At OOBE, press **Shift+F10**, type `osk` and press Enter. The on-screen keyboard opens, and you click the characters you need.

1. In the Intune admin center, go to Devices → Enrollment → Windows → **Automatic Enrollment** and set the **MDM user scope** to **All**. The MAM user scope stays at **None**, and the MDM URLs stay as they are. The same setting is also reachable in the Entra admin center → Entra ID → Mobility (MDM and MAM) → Microsoft Intune.
2. On the vLab host, connect to CL3 from **Hyper-V Manager**. CL3 boots into OOBE: call the device `CL3`, pick **Set up for work or school** and sign in as `User1@<your domain>`. The privacy questions are up to you.

   > ⌨ **Online participants – keyboard layout question:** pick **English (US)**, even on a German keyboard. Still no `@` or `-`? **Shift+F10** → `osk` → Enter brings up the on-screen keyboard.

3. Complete the MFA registration for User1. **Close the enhanced session dialog before Windows Hello starts**, because Hello setup works only in the basic console. Choose a 6-digit PIN.
4. In the Entra admin center under Devices → All devices, check CL3: **Microsoft Entra joined**, MDM **Microsoft Intune**, owner User1, member of `All Windows 11 Devices`. A few minutes later CL3 also appears in the Intune admin center under Devices → Windows.
5. On CL3, type `MDM` in Start and open **Access work or school** → your account → **Info**. Confirm the management server address (`manage.microsoft.com`), select **Sync**, then **Create report** and open the exported report.
6. Still on CL3, open a command prompt and run `dsregcmd /status`.
7. Now test single sign-on: sign out, reconnect with **enhanced session** and sign in as User1 with the **password**.
   - In File Explorer, `\\dc1\LabFiles` opens with no prompt.
   - In a command prompt, `klist` lists tickets for `krbtgt` and `cifs`.
   - In Microsoft Edge, sign in with the work account and open `https://outlook.office.com` – again no prompt.

### Checkpoint

- [ ] The **MDM user scope** reads **All**
- [ ] `dsregcmd /status` on CL3 shows `AzureAdJoined : YES` and `AzureAdPrt : YES`
- [ ] Intune lists CL3 with User1 as primary user
- [ ] Neither `\\dc1\LabFiles` nor Outlook on the web asks for credentials

### Good to know

- **Work account in Settings:** **Disable MDM enrollment when adding work or school account** stays at **No** for the lab. In production, **Yes** stops private devices from landing in Intune just because a user added a work account.
- **Licensing and scope:** auto-enrollment doesn't run without a license that contains Intune and Entra ID P1, MDM user scope or not. When a user is in both the MDM and the MAM user scope, MAM wins on registered devices.
- **Hello PIN and file shares:** the trainer demonstrates that `\\dc1` won't open after signing in with the Hello PIN. The PIN depends on Cloud Kerberos trust, which this course doesn't cover.

**Background:** At sign-in, an Entra joined device receives a Primary Refresh Token (PRT). The PRT provides single sign-on to cloud apps – and, with line of sight to a DC, Kerberos tickets for on-premises resources as well.
