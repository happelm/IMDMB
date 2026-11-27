---
redirect_from:
  - /Instructions/Notes/DAY_03_notes.html
title: 'Day 3 summary – Windows ready for work'
---

# Day 3 summary – Windows ready for work

> This page recaps the lessons of Day 3 in the order of the slides, with the sources behind each statement. It is not a transcript. Points labeled "trainer recommendation" come from field experience, not from Microsoft documentation. Links labeled "community" lead to sources outside Microsoft.

## At a glance

- Each Windows app type takes its own route: Microsoft Store (new), Microsoft 365 Apps, web link, MSI line-of-business and Win32. Win32 is the most flexible and is installed by the Intune Management Extension.
- **Required** apps install by themselves. **Available** apps wait in the Company Portal and need a user group.
- Intune considers a Win32 app installed only when its detection rule confirms it.
- Update rings decide when and how updates install, feature update policies decide the Windows version, and driver update policies decide the drivers.
- Deadline and grace period run on two separate clocks; the one that ends later forces the restart.
- Eligible devices get hotpatch by default. Opt out only with a good reason.
- Autopilot needs the hardware hash in your tenant and an assigned profile **before** OOBE begins.
- **Retire** isn't made for corporate Entra joined Windows devices. Use Wipe, Fresh Start or Autopilot reset.

## Lesson 3.1 – Windows app types

- **Microsoft Store app (new)** installs through the Windows Package Manager, in user or system context. That is how the Company Portal is deployed.
- **Microsoft 365 Apps** are defined in the configuration designer or with an XML file: apps, architecture and update channel.
- A **Windows web link** appears in the **All** list of the Start menu; Start search and the category view may not list it.
- App configuration and app protection for Windows cover only Microsoft Edge.

**Single sign-on prompt in the EEA**

Inside the European Economic Area, Windows asks users once whether their Windows account may sign them in to other Microsoft apps. On managed Windows 11 24H2 and 25H2 devices with the July 2026 security update, admins can accept this on the users' behalf with the registry value `AutoAcceptSsoPermission` (DWORD) = `1`. Use the path given in the article text, `HKLM\SOFTWARE\Policies\Microsoft\Windows\AAD`, which worked in the trainer's lab. The article's screenshot shows `HKLM\SOFTWARE\Policies\Microsoft\AAD` instead.

Sources: [Windows app types](https://learn.microsoft.com/intune/app-management/deployment/deploy-windows#supported-windows-app-types) · [Admin control for SSO prompts in Windows](https://learn.microsoft.com/entra/identity/devices/sso-admin-control)

Exercise: [3.1 – Add and assign one app of each type](../Exercises/EXERCISE_03_1_add-and-assign-one-app-of-each-type.html)

## Lesson 3.2 – Beyond the Store: Win32, scripts, remediations

- A **Win32 app** (`.intunewin`) can be up to 30 GB. The Intune Management Extension (IME) installs it.
- The IME appears on its own when the first Win32 app or PowerShell script targets the user or device. It looks for new Win32 apps every hour and whenever the service or the device restarts.
- **Dependencies** exist only between Win32 apps, with at most 100 per app graph. They install before the app itself, but in no guaranteed order among each other, and each one follows the Win32 retry logic: three attempts, five minutes apart.
- **Remediations** (shown as a demo) require the Windows license verification in Tenant administration → Connectors and tokens → Windows data.

Sources: [Win32 app management](https://learn.microsoft.com/intune/app-management/deployment/win32) · [Add a Win32 app – dependencies](https://learn.microsoft.com/intune/app-management/deployment/add-win32#step-5-dependencies) · [Windows data and license verification](https://learn.microsoft.com/intune/privacy/enable-windows-diagnostic-data)

Exercise: [3.2 – Ship CMTrace as a Win32 app](../Exercises/EXERCISE_03_2_ship-cmtrace-as-a-win32-app.html)

## Lesson 3.3 – Keeping Windows current

**The policy types**

- **Update rings** hold deferral, automatic update behavior, deadlines, grace period and restart behavior.
- **Feature update policies** keep a device on a chosen Windows version or lift it to a newer one, and stop it from going further. When you use them, set the ring's feature update deferral to 0.
- **Driver update policies** approve recommended drivers automatically or leave approval to you.
- Pause halts a ring for up to 35 days. Uninstall removes only the most recent update and also works from a paused ring.
- Never let Group Policy Windows Update settings and update rings act on the same device.

**Deadline and grace period, step by step**

Two clocks run independently:

1. **Deadline** – starts when the device **detects** the update during a scan, which is release date plus deferral, not the release date itself.
2. **Grace period** – starts once the update is installed and a **restart is pending**.

The restart is forced only when **both** clocks have expired, so the clock that ends **later** sets the time. From then on, Windows restarts even within active hours, after a 15-minute notice that the user can't postpone.

Two scenarios, each with a 2-day deadline and a 2-day grace period:

- **Device stays online:** it detects the update Tuesday 10:00 and installs immediately; the restart is pending from Tuesday 11:00. The deadline clock runs out Thursday 10:00, the grace clock Thursday 11:00 → forced restart **Thursday 11:00**.
- **Device switched off after the scan:** it detects the update Tuesday 10:00, but the user shuts it down before the install and returns from vacation the following Monday. The deadline expired Thursday 10:00. The update installs Monday morning, the restart is pending from Monday 09:00, and the grace clock gives the user until **Wednesday 09:00**. Without a grace period, the restart would follow the install immediately.

Further rules:

- With a deadline set, the device downloads and installs the update **as soon as it is offered**. The ring's **Automatic update behavior** applies only until the deadline and is ignored afterward.
- **Auto reboot before deadline = Yes** (recommended) lets Windows restart outside active hours before the deadline. With **No**, Windows waits for the deadline and then restarts, active hours or not.
- Microsoft's recommendation: quality update deadline **1** day, feature update deadline **2** days, grace period 2 days for quality and 7 days for feature updates, and no more than **7 days** from release to install (deferral + deadline + grace).
- The Intune documentation states a deadline range of 2–30 days. In class, the portal accepted **1**, and the Windows Update CSP allows 0–30.
- Maintenance windows (Windows 11 24H2 and later) and deadlines don't mix – pick one. An expired deadline overrides the window.

**Hotpatch, expedite and reports**

- **Hotpatch** applies monthly security updates without a restart. Eligible devices get it by default, provided virtualization-based security (VBS) is running. The default is changed in Tenant administration → Windows Autopatch → Tenant management → **Tenant settings**.
- **Expedite** policies deliver an urgent quality update faster than the ring would.
- **Windows quality update policy** (Devices → Windows updates → Quality updates → Create): since the September to October 2026 rollout, it approves monthly security updates, preview updates, out-of-band updates and .NET Framework updates – automatically or by hand – with its own deferral of 0–30 days. Earlier it held only the hotpatch setting. Its deferral replaces the ring's deferral, while deadlines and grace period still come from the ring. A device in such a policy receives only the updates approved there.
- Several Windows update reports and alerts depend on **Windows diagnostic data** being enabled in Tenant administration → Connectors and tokens → Windows data.

Sources: [Enforce compliance deadlines](https://learn.microsoft.com/windows/deployment/update/wufb-compliancedeadlines) · [Policies for update compliance](https://learn.microsoft.com/windows/deployment/update/update-policies) · [Update ring settings](https://learn.microsoft.com/intune/device-updates/windows/ref-update-ring-settings) · [Policy CSP – Update](https://learn.microsoft.com/windows/client-management/mdm/policy-csp-update) · [Manage update rings](https://learn.microsoft.com/intune/device-updates/windows/manage-update-rings) · [Manage feature updates](https://learn.microsoft.com/intune/device-updates/windows/manage-feature-updates) · [Hotpatch](https://learn.microsoft.com/intune/device-updates/windows/configure-hotpatch) · [Windows quality updates and .NET Framework updates](https://learn.microsoft.com/windows/deployment/windows-autopatch/manage/windows-autopatch-windows-quality-update-overview) · [Windows message center, 2026-09-01](https://learn.microsoft.com/windows/release-health/windows-message-center) · [Windows diagnostic data](https://learn.microsoft.com/intune/privacy/enable-windows-diagnostic-data)

Exercise: [3.3 – Build update rings and steer feature and driver updates](../Exercises/EXERCISE_03_3_build-update-rings-and-steer-feature-and-driver-updates.html)

## Lesson 3.4 – Zero-touch provisioning with Autopilot

**Autopilot**

- Uploading hardware hashes requires **Intune Administrator** or **Policy and Profile Manager** (or a custom role with the Enrollment programs permissions), plus consent for Microsoft Graph PowerShell.
- The profile has to read **Assigned** before the device enters OOBE. Assignment takes a few minutes, and **Sync** doesn't make it faster.
- A dynamic group of all Autopilot devices uses `(device.devicePhysicalIDs -any (_ -startsWith "[ZTDid]"))`.
- Hybrid join through Autopilot requires the Intune Connector for Active Directory. *Trainer recommendation:* go with Entra join.
- **Shift+F10** opens a command prompt during OOBE. An empty file `DisableCMDRequest.TAG` in `C:\Windows\Setup\Scripts` (placed in the image, for example) turns it off. A reset removes the file, so bring it back with a provisioning package. Windows in S mode has it off by default. (Community: [Michael Niehaus, oofhours.com](https://oofhours.com/2020/08/04/disable-shift-f10-in-oobe/))

Sources: [Add devices to Windows Autopilot](https://learn.microsoft.com/autopilot/add-devices) · [Create device groups](https://learn.microsoft.com/autopilot/enrollment-autopilot) · [Enrollment Status Page](https://learn.microsoft.com/intune/device-enrollment/windows/setup-status-page)

**Device actions**

- **Wipe** resets the device and can keep user data. **Fresh Start** removes the apps the OEM preinstalled and can also keep user data.
- **Autopilot reset** is for Entra joined devices only. It clears personal files, apps and settings while the device stays registered in Entra ID and Intune – the way to pass a device to its next user.
- **Retire** on an Entra joined Windows device: the portal states *"Retiring a device isn't supported for Entra-joined Windows devices"*. Learn warns that retire and delete remove the BitLocker key protectors, so save the BitLocker recovery key and the LAPS password beforehand. After a retire, no Entra account can sign in anymore.
- **Delete** removes the device from Intune, removes company data and retires it, with the same BitLocker and LAPS warning.
- **Device cleanup rules** hide devices after a set time without check-in; compliance plays no part.

Source: [Retire a device](https://learn.microsoft.com/intune/device-management/actions/retire?pivots=windows)

Exercise: [3.4 – Provision CL4 with Windows Autopilot](../Exercises/EXERCISE_03_4_provision-cl4-with-windows-autopilot.html)

## Lesson 3.5 – macOS with Intune (optional)

This lesson is taught only when the class chooses it. It covers Apple basics in short, enrolling a Mac with automated device enrollment, Platform SSO, configuration, apps and shell scripts, security and support. The trainer demonstrates a Mac from unboxing to Platform SSO; there is no participant exercise. The details are on the lesson's slides in your course PDF.

## Your exercises today

1. Exercise 3.1: added one app of each Windows type and assigned it.
2. Exercise 3.2: packaged CMTrace as a Win32 app and deployed it.
3. Exercise 3.3: built update rings and controlled feature and driver updates.
4. Exercise 3.4: provisioned CL4 with Windows Autopilot.

## Before Day 4

> If you haven't done it yet, create a fresh Google account (@gmail.com) at home. Day 4 uses it to bind your tenant to Managed Google Play. Create it outside the classroom – Google blocks many sign-ups coming from one network.
