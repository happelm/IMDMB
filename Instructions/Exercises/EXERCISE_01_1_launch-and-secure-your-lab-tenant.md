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

1. Go to `https://lms.godeploy.it` on the lab host and create an account of your own with **Register Now**. Use the registration form – **Sign in with Microsoft** fails in most cases.
2. Enter the product key from the trainer, then start the course with **Launch Lab**. Give provisioning a few minutes.
3. Under **Office 365 Tenant Credentials**, copy the user name and the password into Notepad. The password field scrolls – check that you have *all* of it. The VMs and lab instructions shown in GoDeploy aren't used in this course.
4. Still on the lab host, sign in to the Microsoft 365 admin center (`admin.cloud.microsoft`) as **MOD Administrator** with those credentials.
5. Set up MFA when the prompt appears. Any authenticator app will do; for an app that isn't from Microsoft, pick **I want to use a different authenticator app**.
6. Look at Billing → Your products in the Microsoft 365 admin center: the tenant comes with 20 Microsoft 365 E5 licenses, and all of them are assigned.
7. Free some licenses: under Users → Active users, delete two or three demo users such as Megan Bowen, Lynne Robbins and Joni Sherman. **MOD Administrator must stay.**
8. In the same browser window, open the Entra admin center (`entra.microsoft.com`) and the Intune admin center (`intune.microsoft.com`) and make sure both load.

### Checkpoint

- [ ] You can sign in as MOD Administrator with MFA
- [ ] Two or more Microsoft 365 E5 licenses are unassigned
- [ ] Both admin centers – Entra and Intune – load with that account

### Good to know

- **Two weeks:** the tenant runs for two weeks from launch and is deleted afterwards. Keep nothing in it that you still need.
- **No MFA push?** Close the browser completely and sign in once more.
- **Online participants:** files from your notebook don't reach the vLab. Bring links and text across with Ctrl+Shift+Alt+C and Ctrl+Shift+Alt+V.
