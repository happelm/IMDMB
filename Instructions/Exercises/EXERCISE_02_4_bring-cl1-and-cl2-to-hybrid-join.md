---
redirect_from:
  - /Instructions/Labs/LAB_02_4_hybrid-join-cl1-and-cl2.html
title: 'Exercise 2.4 – Bring CL1 and CL2 to hybrid join'
lab:
    title: 'Exercise 2.4 – Bring CL1 and CL2 to hybrid join'
    module: 'Day 2 – Managing Windows devices'
---

# Exercise 2.4 – Bring CL1 and CL2 to hybrid join

**Estimated time:** 60 minutes

**Goal:** Take the domain-joined clients CL1 and CL2 to Microsoft Entra hybrid join and into Intune, and confirm both steps on the client itself.

Done earlier: users are synced and licensed (Exercise 1.3) and the MDM user scope is **All** (Exercise 2.3). CL1 and CL2 already sit in `OU=Cloud`, yet Connect Sync exports them to Entra ID only once they have written their `userCertificate` – which happens in this lab.

1. On DC1, create a GPO named `Intune Auto-Enrollment` in Group Policy Management and link it to `OU=Workstations` (below `OU=Cloud`, with the sub-OUs Finance for CL1 and Sales for CL2).
2. In the GPO, go to Computer Configuration → Policies → Administrative Templates → Windows Components → MDM, set **Enable automatic MDM enrollment using default Azure AD credentials** to Enabled and select the credential type **User Credential**.
3. On SRV1, launch **Azure AD Connect** from the desktop and choose **Configure** → **Configure device options**. Sign in as Global Administrator; should Windows offer to register the device, pick **No, sign in to this app only**.
4. Continue with **Configure Hybrid Microsoft Entra ID join** → **Windows 10 or later domain-joined devices**: forest `training.flane`, authentication service **Microsoft Entra ID**, enterprise admin `TRAINING\Administrator`, then **Configure**. **Close the wizard afterwards**, since an open wizard holds up the sync.
5. On CL1 and CL2, run `gpupdate /force` and **restart** – signing out won't do.
6. Back on SRV1, start a delta sync:

   ```powershell
   Start-ADSyncSyncCycle -PolicyType Delta
   ```

7. Still on SRV1, open Synchronization Service → Operations. The delta import reports **2 updates**, one each for CL1 and CL2. What you see are the changed objects, not the `userCertificate` attribute.
8. In the Entra admin center under Devices → All devices, CL1 and CL2 now read **Microsoft Entra hybrid joined**, with registered **Pending**. Rather than wait, complete the join on each client – either in Task Scheduler → Microsoft → Windows → Workplace Join → **Automatic-Device-Join** → **Run**, or from an elevated command prompt:

   ```cmd
   dsregcmd /join
   ```

9. On CL1, run `dsregcmd /status` and put it next to the CL3 output: CL1 additionally shows `DomainJoined : YES`.
10. Still on CL1, find the hybrid join in Event Viewer under Applications and Services Logs → Microsoft → Windows → **User Device Registration** → Admin.
11. Then look for the MDM enrollment in Event Viewer under Applications and Services Logs → Microsoft → Windows → **DeviceManagement-Enterprise-Diagnostics-Provider** → Admin: event `75` means auto MDM enrollment succeeded, `76` means it failed. Under Task Scheduler → Microsoft → Windows → EnterpriseMgmt you find the enrollment task the GPO created.

### Checkpoint

- [ ] `AzureAdJoined : YES` and `DomainJoined : YES` on both CL1 and CL2
- [ ] Entra ID shows a registration date for CL1 and CL2 instead of **Pending**
- [ ] The Intune admin center lists CL1 and CL2 under Devices → Windows
- [ ] You located the join in the User Device Registration log, and event `75` or `76` in the DeviceManagement-Enterprise-Diagnostics-Provider log

### Good to know

- **Old name, one option:** the ADMX on DC1 still says "Azure AD". **Device Credential** is supported only for co-management and Azure Virtual Desktop multi-session hosts.
- **Patience:** the MDM URL can take one more restart to show up in `dsregcmd /status`. The EnterpriseMgmt task retries the enrollment every 5 minutes, so a short wait is normal.
- **Class speed vs. production:** the manual sync cycle, the Automatic-Device-Join run and the restarts only speed up the classroom. In production you simply wait – the task runs at every sign-in and every hour, the sync every 30 minutes.
- **Cloud Sync banner:** Azure AD Connect may suggest moving to Microsoft Entra Cloud Sync. You can ignore that here.
- **Service connection point:** the wizard writes an SCP to AD, visible on DC1 in ADSI Edit → Configuration partition → Services → Device Registration Configuration. Without the SCP, a client has no idea which tenant to join.

**Background:** The GPO does nothing more than trigger the enrollment. Without hybrid join and a PRT for the user, the enrollment task fails.

By the end of the day you have two hybrid joined clients (CL1, CL2) and one Entra joined client (CL3). Should one client not get there, move on – a single device that went through the process is enough.
