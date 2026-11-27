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

1. DC1: Active Directory Domains and Trusts → right-click the top node **Active Directory Domains and Trusts** (not the domain) → Properties → add your custom domain from Exercise 1.2 as UPN suffix.
2. DC1: Active Directory Users and Computers → `OU=Cloud`: change the UPN suffix of User1 and User2 to your custom domain.
3. SRV1 (`TRAINING\Administrator`): sign in to the Entra admin center in Microsoft Edge. If you are asked to create a passkey, choose **Not now**.
4. Entra admin center → Entra ID → Entra Connect → **Get started** → **Manage** → **Download Connect Sync Agent**, then start the installation.
5. Choose **Customize**. Leave the required components unchanged.
6. User sign-in: **Password Hash Synchronization**. Leave **Enable single sign-on** cleared. Sign in with your tenant admin; if Windows offers to register the device, choose **No, sign in to this app only**.
7. Connect your directories: add `training.flane`, keep **Create new AD account** and enter `TRAINING\Administrator`.
8. Microsoft Entra sign-in configuration: your custom domain shows **Verified**, `training.flane` shows **Not added**. Select **Continue without matching all UPN suffixes to verified domains** and keep `userPrincipalName` as the sign-in attribute.
9. Domain and OU filtering: select only `OU=Cloud`. Don't use group filtering.
10. Optional features: turn on **Password writeback**. Finish the wizard with an initial synchronization.
11. Microsoft 365 admin center → Users → Active users: select User1 and User2 → **Manage product licenses** → **Assign more** → **Microsoft 365 E5**.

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
