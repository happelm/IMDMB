---
redirect_from:
  - /Instructions/Labs/LAB_01_3_sync-your-users.html
title: 'Exercise 1.3 – Synchronize AD users with Connect Sync'
lab:
    title: 'Exercise 1.3 – Synchronize AD users with Connect Sync'
    module: 'Day 1 – Identity first'
---

# Exercise 1.3 – Synchronize AD users with Connect Sync

**Estimated time:** 45 minutes

**Goal:** Use Microsoft Entra Connect Sync on SRV1 to bring the users of `OU=Cloud` into Entra ID with password hash synchronization, then give User1 and User2 a license.

1. On DC1, open Active Directory Domains and Trusts, right-click the top node **Active Directory Domains and Trusts** – not the domain – and under Properties add your custom domain from Exercise 1.2 as a UPN suffix.
2. Still on DC1, go to `OU=Cloud` in Active Directory Users and Computers and switch User1 and User2 to the UPN suffix of your custom domain.
3. Sign in to SRV1 as `TRAINING\Administrator` and open the Entra admin center in Microsoft Edge. Answer a passkey prompt with **Not now**.
4. In the Entra admin center, go to Entra ID → Entra Connect, select **Get started** → **Manage** → **Download Connect Sync Agent** and run the installer.
5. Pick **Customize** and keep the required components as they are.
6. For user sign-in, select **Password Hash Synchronization** and keep **Enable single sign-on** cleared. Sign in with your tenant admin. When Windows offers to register the device, answer **No, sign in to this app only**.
7. On Connect your directories, add `training.flane`, leave **Create new AD account** selected and enter `TRAINING\Administrator`.
8. On Microsoft Entra sign-in configuration, your custom domain is **Verified** and `training.flane` is **Not added**. Select **Continue without matching all UPN suffixes to verified domains** and leave `userPrincipalName` as the sign-in attribute.
9. On Domain and OU filtering, select `OU=Cloud` and nothing else. Group filtering stays off.
10. On Optional features, turn on **Password writeback**, then let the wizard finish with an initial synchronization.
11. In the Microsoft 365 admin center under Users → Active users, select User1 and User2, choose **Manage product licenses** → **Assign more** and add **Microsoft 365 E5**.

### Checkpoint

- [ ] Entra ID lists User1 and User2 with **On-premises sync enabled** = Yes and a UPN in your custom domain
- [ ] `Cloud Users` arrived as a synced group that contains User1 and User2
- [ ] User1 and User2 each hold a Microsoft 365 E5 license

### Good to know

- **Usage location:** synced users get United States automatically, which is fine for the lab.
- **Wizard warnings:** the TPM warning on SRV1 is expected. Should password writeback fail at the end, select **Previous** and then **Next**. The Health agent warning disappears after **Exit**.
- **Read-only in the cloud:** attributes that come from AD can only be changed in AD.
- **OU filter:** take an OU out of the filter and its users are deleted in Entra ID. They can be restored for 30 days.
- **Where are CL1 and CL2?** They sit in `OU=Cloud` but stay invisible in Entra ID for now. Connect Sync only exports computers whose `userCertificate` the client wrote during hybrid join – that happens on Day 2.

### Background

- **Customize instead of Express:** Express assumes a routable domain. `training.flane` isn't one, so users sign in with the suffix of your custom domain.
- **No Seamless SSO:** once Windows devices are joined (Day 2), they get single sign-on from the Primary Refresh Token (PRT). Seamless SSO only matters for older domain-joined devices.
- **Tier 0:** whoever controls the sync server controls your identities. Protect SRV1 like a domain controller.

**Optional:** on SRV1, trigger a delta sync from PowerShell and follow it in the Synchronization Service Manager:

```powershell
Start-ADSyncSyncCycle -PolicyType Delta
```
