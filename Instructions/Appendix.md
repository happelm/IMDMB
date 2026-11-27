---
title: 'Appendix'
lab:
    title: 'Appendix'
    module: 'Appendix'
---

# Appendix

## Join types

| | Microsoft Entra registered | Microsoft Entra joined | Microsoft Entra hybrid joined |
|---|---|---|---|
| Typical owner | User (BYOD) | Organization | Organization |
| Sign-in to Windows with | Local or Microsoft account | Entra ID account | AD DS account |
| Joined to AD DS | No | No | Yes |
| In this course | – | CL3 (Exercise 2.3), CL4 (Exercise 3.4) | CL1, CL2 (Exercise 2.4) |

## Log map – Windows

| Layer | Question | Where to look |
|---|---|---|
| Identity | Joined the way you think? PRT? | `dsregcmd /status` · Event Viewer → Applications and Services Logs → Microsoft → Windows → User Device Registration → Admin |
| Enrollment | Enrolled – once, with which MDM? | Settings → Accounts → Access work or school → Info · `HKLM\SOFTWARE\Microsoft\Enrollments` |
| Delivery | Did the MDM channel process it? | Event Viewer → Applications and Services Logs → Microsoft → Windows → DeviceManagement-Enterprise-Diagnostics-Provider → Admin |
| Execution – policies | Which value is applied? | `MDMDiagHtmlReport.html` · `HKLM\SOFTWARE\Microsoft\PolicyManager\current\device` |
| Execution – apps, scripts | Did the IME run it? | `C:\ProgramData\Microsoft\IntuneManagementExtension\Logs` – `IntuneManagementExtension.log`, `AppWorkload.log`, `AgentExecutor.log`, `HealthScripts.log` |
| Windows LAPS | Password backed up and rotated? | Event Viewer → Applications and Services Logs → Microsoft → Windows → LAPS → Operational |

## Collecting logs from Windows

| Who | How | Result |
|---|---|---|
| User | Settings → Accounts → Access work or school → Export your management log files | `C:\Users\Public\Documents\MDMDiagnostics` |
| Admin | Intune admin center → Devices → All devices → device → Collect diagnostics | Diagnostics package on the device page |
| Command line | `mdmdiagnosticstool.exe -area "DeviceEnrollment;DeviceProvisioning;Autopilot" -zip "C:\Users\Public\Documents\MDMDiagReport.zip"` | Zip with MDM report, registry dump and event log |

## Intune Management Extension logs

| Log | Use it for |
|---|---|
| `IntuneManagementExtension.log` | Main log: check-ins, policy requests, processing, reporting |
| `AppWorkload.log` | Win32 app deployment |
| `AgentExecutor.log` | PowerShell script execution |
| `HealthScripts.log` | Remediations |
