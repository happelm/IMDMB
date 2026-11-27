---
redirect_from:
  - /Instructions/Labs/LAB_03_2_deploy-a-win32-app.html
title: 'Exercise 3.2 – Ship CMTrace as a Win32 app'
lab:
    title: 'Exercise 3.2 – Ship CMTrace as a Win32 app'
    module: 'Day 3 – Windows ready for work'
---

# Exercise 3.2 – Ship CMTrace as a Win32 app

**Estimated time:** 30 minutes

**Goal:** Roll out CMTrace as a required Win32 app and trace the install on CL3 in the Intune Management Extension log.

1. In the Intune admin center, go to Apps → Windows → Create → **Windows app (Win32)** and select the package `C:\Scripts\cmtrace.intunewin`. `cmtraceinstall.ps1` and `cmtraceremove.ps1` are already inside, so there is nothing to package.
2. Under App information, enter the name `CMTrace`, version `5.0` and the logo `FlaneLogo.png` from `C:\Scripts`. The remaining required fields are up to you.
3. Set program and detection as follows:

   | Setting | Value |
   |---|---|
   | Install command | `PowerShell.exe -executionpolicy Bypass -file "cmtraceinstall.ps1"` |
   | Uninstall command | `PowerShell.exe -executionpolicy Bypass -file "cmtraceremove.ps1"` |
   | Install behavior | System |
   | Detection rules | Manually configure: **File**, path `C:\Windows`, file or folder `CMTrace.exe`, detection method **File or folder exists** |

4. Assign the app as **Required** to `All Windows 11 Devices`.
5. On CL3, wait for CMTrace to install – the Intune Management Extension looks for new Win32 apps every hour, and restarting CL3 is quicker. Then open `C:\ProgramData\Microsoft\IntuneManagementExtension\Logs\AppWorkload.log` in CMTrace and locate the download, install and detection of `CMTrace`.

### Checkpoint

- [ ] CL3 has `C:\Windows\CMTrace.exe`
- [ ] `AppWorkload.log` records the install and the detection of `CMTrace`
- [ ] The Intune admin center reports **Installed** for CL3

### Good to know

- **First Win32 app is slower:** the Intune Management Extension installs itself the first time a Win32 app or PowerShell script targets the user or device.
- **Dependencies:** only Win32 apps can depend on each other (up to 100 per app graph). Intune installs the dependencies before the app, but in no set order among themselves.

**Background:** Whether Intune reports **Installed** depends on the detection rule – the exit code of the install command on its own doesn't settle it.
