---
redirect_from:
  - /Instructions/Labs/LAB_05_1_apple-mdm-push-certificate.html
title: 'Exercise 5.1 – Connect Intune to Apple with the push certificate'
lab:
    title: 'Exercise 5.1 – Connect Intune to Apple with the push certificate'
    module: 'Day 5 – Managing iOS devices'
---

# Exercise 5.1 – Connect Intune to Apple with the push certificate

**Estimated time:** 15 minutes (optional – only if you have an Apple Account)

**Goal:** Create the Apple MDM push certificate. Without it, Intune can't manage a single iPhone, iPad or Mac.

**You need:** an Apple Account. A personal one is fine for this lab tenant – the certificate only shows up under your account in the Apple Push Certificates Portal. For production, use a company Apple Account (see Good to know).

1. In the Intune admin center, go to Devices → Enrollment, open the **Apple** tab and select Prerequisites → **Apple MDM Push certificate**. Select **I agree** and then **Download your CSR**; a `.csr` file appears in Downloads.
2. Select **Create your MDM Push Certificate** to open the Apple Push Certificates Portal, and sign in with your Apple Account (two-step verification).
3. In the portal, choose **Create a Certificate**, accept the terms, add a note (your tenant name, for example), upload the `.csr` file and select **Download**. The result is a `.pem` file.
4. Return to Intune, enter the Apple Account you just used and upload the `.pem` file.

### Checkpoint

- [ ] Status reads **Active**, **Days until expiration** reads 365
- [ ] You know which Apple Account the certificate belongs to

### Good to know

- **Renew, don't recreate:** renew the certificate every year with **Renew** in the Apple portal and the **same Apple Account** – never with **Create a Certificate**. After the expiry date, a 30-day grace period follows. A new certificate, a different Apple Account or a missed grace period forces every Apple device to enroll again.
- **Company Apple Account:** pick one several admins can reach, with a monitored mail address, and put the renewal date in more than one calendar. Renew the push certificate, the ADE token and the VPP token on the same day (trainer recommendation).

**Background:** Intune wakes Apple devices through the Apple Push Notification service, and the certificate links your tenant to that service.
