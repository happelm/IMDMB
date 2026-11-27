---
redirect_from:
  - /Instructions/Labs/LAB_04_1_connect-managed-google-play.html
title: 'Exercise 4.1 – Link your tenant to Managed Google Play'
lab:
    title: 'Exercise 4.1 – Link your tenant to Managed Google Play'
    module: 'Day 4 – Android and compliance'
---

# Exercise 4.1 – Link your tenant to Managed Google Play

**Estimated time:** 20 minutes

**Goal:** Link your tenant to Managed Google Play with the Google account you set up before the course. Every Android Enterprise enrollment and every Google Play app builds on this link.

1. In the Intune admin center, go to Devices → Enrollment, open the **Android** tab and select Prerequisites → **Managed Google Play**. Select **I agree** (Microsoft may share data with Google) and then **Launch Google to connect now**.
2. Enter your @gmail.com address. When Google warns that this is a personal email address, select **Sign up for Android only** (the link at the bottom of the page) and sign in. Google may want a phone number.
3. Complete the sign-up form:

   | Setting | Value |
   |---|---|
   | Organization name | your tenant domain |
   | Enterprise mobility management (EMM) provider | Microsoft Intune |
   | Data protection officer, EU representative | optional, leave empty |

   Accept the Managed Google Play agreement and select **Complete registration**.
4. Return to the Intune admin center. The redirect often fails on the first attempt, so refresh the page. If the status still isn't green, go through steps 1–3 once more – the second pass is quick, since you are already signed in.

### Checkpoint

- [ ] The Intune admin center shows Managed Google Play with a green status
- [ ] Apps → Android contains the default apps Intune adds after the binding, such as Microsoft Intune, Intune Company Portal, Managed Home Screen and Microsoft Authenticator

### Good to know

- **Gmail vs. Entra account:** Microsoft recommends binding with a Microsoft Entra account rather than a Gmail account. In lab hoster tenants that route breaks at the final step, which is why the course uses a Gmail account. Existing Gmail bindings remain supported.
- **Reusing a Google account:** for a new tenant, first delete the old organization – sign in at `play.google.com/work` → Admin settings → delete the organization.
- **Tenant-wide:** the binding belongs to the tenant. Disconnect it later and every Android Enterprise device loses management.

**Background:** Intune manages Android Enterprise devices through Google's APIs. No connection means no work profile, no corporate-owned enrollment and no Managed Google Play apps.
