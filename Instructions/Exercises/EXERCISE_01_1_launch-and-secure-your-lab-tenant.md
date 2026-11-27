---
redirect_from:
  - /Instructions/Labs/LAB_01_1_set-up-your-tenant.html
title: 'Exercise 1.1 – Launch and secure your lab tenant'
lab:
    title: 'Exercise 1.1 – Launch and secure your lab tenant'
    module: 'Day 1 – Identity first'
---

# Exercise 1.1 – Launch and secure your lab tenant

**Estimated time:** 30 minutes

**Goal:** Start a Microsoft 365 E5 tenant of your own, protect the admin account with MFA and make room for the licenses your lab users need.

Work on the lab host only. The browser on your own notebook is usually signed in to your company tenant – one wrong tab and you change production.

> [!IMPORTANT]
> **Online participants (Fast Lane Remote Labs) – copy and paste:** copy with **Ctrl+Shift+Alt+C** and paste with **Ctrl+Shift+Alt+V**. The normal Ctrl+C / Ctrl+V don't work between your computer and the remote lab.

1. Lab host: open `https://lms.godeploy.it` → **Register Now** and create your own account. **Sign in with Microsoft** usually fails – use the registration form.
2. Register the product key you got from the trainer. Open the course and select **Launch Lab**. Provisioning takes a few minutes.
3. Copy the user name and the *complete* password from **Office 365 Tenant Credentials** into Notepad – the password field scrolls, so make sure you get all of it. Ignore the VMs and lab instructions in the GoDeploy portal.
4. Open the Microsoft 365 admin center (`admin.cloud.microsoft`) on your lab host and sign in as **MOD Administrator** with these credentials.
5. Register MFA when you are asked. Any authenticator app works – for a non-Microsoft app choose **I want to use a different authenticator app**.
6. Microsoft 365 admin center → Billing → Your products: your tenant has 20 Microsoft 365 E5 licenses and none are free.
7. Microsoft 365 admin center → Users → Active users: delete two or three demo users, for example Megan Bowen, Lynne Robbins and Joni Sherman. **Never delete MOD Administrator.**
8. Open the Entra admin center (`entra.microsoft.com`) and the Intune admin center (`intune.microsoft.com`) in the same window and check that both load.

### Checkpoint

- [ ] You can sign in as MOD Administrator with MFA
- [ ] Two or more Microsoft 365 E5 licenses are unassigned
- [ ] Both admin centers – Entra and Intune – load with that account

### Good to know

- **Two weeks:** the tenant runs for two weeks from launch and is deleted afterwards. Keep nothing in it that you still need.
- **No MFA push?** Close the browser completely and sign in once more.
- **Online participants:** files from your notebook don't reach the vLab. Bring links and text across with Ctrl+Shift+Alt+C and Ctrl+Shift+Alt+V.
