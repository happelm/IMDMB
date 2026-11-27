---
redirect_from:
  - /Instructions/Labs/LAB_03_3_windows-update.html
title: 'Exercise 3.3 – Build update rings and steer feature and driver updates'
lab:
    title: 'Exercise 3.3 – Build update rings and steer feature and driver updates'
    module: 'Day 3 – Windows ready for work'
---

# Exercise 3.3 – Build update rings and steer feature and driver updates

**Estimated time:** 45 minutes

**Goal:** Set up a test ring and a broad ring, pause and resume a ring, lock the Windows version with a feature update policy and take control of driver updates.

**Background:** Update rings govern *when* and *how* a device installs updates. Feature update policies govern *which* Windows version it runs. Driver update policies decide which drivers Windows Update is allowed to install.

Unless a step says otherwise, you work in the Intune admin center under Devices → Windows → **Windows updates**.

1. Start with the hotpatch banner at the top. Hotpatch is on by default – leave it on.
2. Under **Update rings**, create the profile `Test Ring`:

   | Setting | Value |
   |---|---|
   | Quality update deferral period (days) | 0 |
   | Feature update deferral period (days) | 0 |
   | Microsoft product updates, Windows drivers | Allow (default) |
   | Automatic update behavior | Auto install and restart at maintenance time |
   | Deadline for quality updates (days) | 1 |
   | Grace period (days) | 0 |
   | Auto reboot before deadline | Yes |

   Assign it to `All Windows 11 Devices`.
3. Create a second ring, `Broad Ring`, with identical settings except a quality update deferral period of **10** days. Leave it unassigned – all lab devices belong to the test ring.
4. On `Test Ring`, choose **Pause** → **Quality** updates, check the ring status and then **Resume** quality updates.
5. Under **Feature updates**, create the profile `Anchor Windows 11 26H2`: feature update to deploy **Windows 11, version 26H2**, **Make available to users as a required update**, rollout option **Make update available as soon as possible**. Assign it to `All Windows 11 Devices`.
6. Under **Driver updates**, create the profile `Driver Updates` with the approval method **Manually approve and deploy driver updates** and assign it to `All Windows 11 Devices`.
7. In Tenant administration → Connectors and tokens → **Windows data**, turn on **Enable features that require Windows diagnostic data in processor configuration** and save.
8. Finally, open Reports → **Windows updates** and browse the reports on offer.

### Checkpoint

- [ ] `Test Ring` is assigned to `All Windows 11 Devices` and `Broad Ring` exists
- [ ] Quality updates in `Test Ring` were paused and resumed
- [ ] `Anchor Windows 11 26H2` and `Driver Updates` are assigned
- [ ] Windows diagnostic data is on

### Good to know

- **Pause:** it lasts at most 35 days; after that the ring resumes by itself. **Uninstall** in a paused ring only removes the most recent update.
- **Rings in production:** each ring gets its own device group, and the broad ring goes to all devices minus the groups of the earlier rings. A device in two rings receives conflicting settings.
- **Empty reports:** the VMs already run 26H2 and receive no hardware drivers, so the feature update and driver reports remain empty in the lab.

### Background

- **Deadline and grace period:** the deadline starts when the device finds the update, the grace period when a restart becomes pending. Windows forces the restart at whichever of the two ends later. The [Day 3 notes](../Summaries/DAY_03_summary.html) go into detail.
- **Why the deadline field takes 1:** the Intune documentation lists 2–30 days, yet the portal saved 1 in class. The Windows Update CSP allows 0–30, and Microsoft recommends 1 day for quality updates.
