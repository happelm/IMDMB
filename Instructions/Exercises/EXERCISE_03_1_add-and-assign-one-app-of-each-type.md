---
redirect_from:
  - /Instructions/Labs/LAB_03_1_deploy-windows-apps.html
title: 'Exercise 3.1 – Add and assign one app of each type'
lab:
    title: 'Exercise 3.1 – Add and assign one app of each type'
    module: 'Day 3 – Windows ready for work'
---

# Exercise 3.1 – Add and assign one app of each type

**Estimated time:** 60 minutes

**Goal:** Confirm that last night's scheduled restart happened, then add one app of every type – Microsoft Store, Microsoft 365 Apps, web link and line-of-business (MSI) – and assign each as required or available.

**Background:** Every app type installs in its own way and comes with its own limits. The trainer may divide the apps between you and your neighbor.

## Before you start: check the scheduled restart

Exercise 2.6 assigned `Win CO CS Daily Reboot` (Reboot CSP, every day at 18:00) to `All Windows 11 Devices`.

1. On the vLab host, open **Hyper-V Manager** and read the **Uptime** column for CL1, CL2 and CL3. At 09:00 you should see roughly 15 hours.
2. Shorter uptime can mean that Windows Update restarted the VM once more overnight. On CL3, open PowerShell and list the last restarts with process and reason:

   ```powershell
   Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='User32'; Id=1074} -MaxEvents 5 | Format-List TimeCreated, Message
   ```

   The entry at 18:00 comes from the Reboot CSP. For every other entry, **Message** tells you the process and the reason.

## Add the apps

Every app starts in the Intune admin center under Apps → Windows → **Create**.

1. Pick **Microsoft Store app (new)**, search for `Company Portal` and add it with install behavior **System**. Assign it as **Required** to **All devices**.
2. Pick **Microsoft Store app (new)** again and add any second app you like. Assign it as **Available** to `Cloud Users`.
3. Pick **Microsoft 365 Apps** → Windows 10 and later, choose the suite `Microsoft 365 Apps` and the configuration settings format **Configuration designer**:

   | Setting | Value |
   |---|---|
   | Apps | Word, Excel, PowerPoint (clear all others) |
   | Architecture | 64-bit |
   | Update channel | Monthly Enterprise Channel |

   Assign it as **Available** to `Cloud Users`.
4. Pick **Windows web link**, call it `Fast Lane Homepage` with the app URL `https://www.flane.de` and assign it as **Required** to `All Windows 11 Devices`.
5. Pick **Line-of-business app**, upload `C:\Scripts\intunepro.msi` and assign it as **Available** to `Cloud Users`.
6. On CL3, signed in as User1, open the Company Portal and install the available apps.
7. In the Intune admin center under Devices → Windows → CL3, open the app views of the device (managed apps and app inventory) and compare them with what you installed.

### Checkpoint

- [ ] You noted the uptime of CL1–CL3 and found Event 1074 at 18:00 on CL3
- [ ] Company Portal and `Fast Lane Homepage` reach CL3 with no user action
- [ ] Store app, Microsoft 365 Apps and `intunepro.msi` were installed on CL3 from the Company Portal
- [ ] `Fast Lane Homepage` appears in Start → **All** (search doesn't find it)

### Good to know

- **Where the web link shows up:** in the **All** list of the Start menu. In class, neither the category view nor Start search showed it, which made it look as if it hadn't arrived.
- **Available vs. required:** **Available** apps need a user group, because the user installs them from the Company Portal. **Required** apps install by themselves, to users or devices.
- **Company Portal as a Store app:** Windows doesn't ship the Company Portal. As a required Store app, it is there for every user of the device.
