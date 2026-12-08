---
redirect_from:
  - /Instructions/Labs/LAB_02_6_configuration-profiles.html
title: 'Exercise 2.6 – Deliver settings with profiles and filters'
lab:
    title: 'Exercise 2.6 – Deliver settings with profiles and filters'
    module: 'Day 2 – Managing Windows devices'
---

# Exercise 2.6 – Deliver settings with profiles and filters

**Estimated time:** 60 minutes

**Goal:** Push settings through a template, a custom OMA-URI, the settings catalog and the properties catalog, and use assignment filters to narrow down who gets them.

Every profile in this exercise starts in the Intune admin center under Devices → Configuration → **Create** → **New policy**, platform **Windows 10 and later**.

1. Under Templates, pick **Device restrictions** and build the profile `Win CO Device Restrictions`: General → **End processes from Task Manager** = Block, and under Start hide **Recently added apps** and **Most used apps**. Assign it to `All Windows 11 Devices`.
2. In the Intune admin center, go to Tenant administration → **Assignment filters** → **Create** → **Managed devices** and create the filter `Win Corporate Devices` for platform **Windows 10 and later** with this rule:

   ```text
   (device.deviceOwnership -eq "Corporate")
   ```

   Check **Preview devices** – it lists CL1, CL2 and CL3 – and save the filter.
3. Back in `Win CO Device Restrictions`, go to Properties → Assignments → **Edit filter**, choose **Include filtered devices in assignment** and pick `Win Corporate Devices`.
4. Under Templates, pick **Custom** and build the profile `Win CO CS Daily Reboot` with a single OMA-URI setting of data type **String**. As the value, enter today at 18:00 in ISO 8601 format, for example `2026-10-20T18:00:00`. Assign it to `All Windows 11 Devices`.

   ```text
   ./Device/Vendor/MSFT/Reboot/Schedule/DailyRecurrent
   ```

5. In the **Settings catalog**, build the profile `Win CO SC OneDrive Settings` and set OneDrive → **Silently sign in users to the OneDrive sync app with their Windows credentials** to Enabled. Assign it to `Cloud Users`.
6. In the **Properties catalog**, build the profile `Win Inventory` with every property class except Registry. Assign it to `All Windows 11 Devices`.
7. On CL3, select **Sync** under Access work or school → your account → Info, then check under Access work or school → Info → **Create report** that the profiles appear.
8. In the Intune admin center, open Devices → Windows → CL3 → **Device configuration** for the status of each profile. Open one profile, go to **Device assignment status** and select **Generate report**.
9. Test the Task Manager block as a standard user: User1 joined CL3 and is therefore a local administrator, and the setting only applies to non-administrators.
    - Sign out of CL3 and sign in as `User2@<your domain>` with the **password** in the **basic console** – close the enhanced session dialog. Enhanced session runs over RDP, and User2 has no Remote Desktop sign-in right on CL3.
    - If Windows Hello setup starts, close the MFA window. That cancels the setup and takes you to the desktop. Once MFA is confirmed, the PIN can no longer be skipped.
    - Open Task Manager, select any process, even one of your own such as Notepad – **End task** is grayed out.
    - Sign out and sign in again as User1.

### Checkpoint

- [ ] Every profile reports **Succeeded** for CL3
- [ ] The preview of `Win Corporate Devices` shows CL1–CL3
- [ ] As User2, **End task** in Task Manager is grayed out on CL3
- [ ] At 18:00, CL3 restarts

### Good to know

- **Filters:** a tenant holds up to 200 assignment filters. Exclusions can't mix user and device groups – that is what a filter is for.
- **Properties catalog:** its data can take up to 24 hours to appear in Resource Explorer.
- **End processes from Task Manager:** maps to `TaskManager/AllowEndTask` and blocks non-administrators only. Local administrators can still end tasks, even though the policy arrived.
- **Check-in:** a device checks in on its own about every 8 hours. A manual sync or a restart speeds that up; the portal status follows the device, never the reverse.

**Background:** Whether template, settings catalog or custom OMA-URI – everything ends up as CSP settings on the device. The CSP documentation on Learn gives you path, format and scope for each setting.
