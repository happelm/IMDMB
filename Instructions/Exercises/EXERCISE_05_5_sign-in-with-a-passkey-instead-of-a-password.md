---
redirect_from:
  - /Instructions/Labs/LAB_05_5_passwordless-and-passkeys.html
title: 'Exercise 5.5 – Sign in with a passkey instead of a password'
lab:
    title: 'Exercise 5.5 – Sign in with a passkey instead of a password'
    module: 'Day 5 – Managing iOS devices'
---

# Exercise 5.5 – Sign in with a passkey instead of a password

**Estimated time:** 20 minutes

**Goal:** Register Microsoft Authenticator for User1 on the Android test device, switch on phone sign-in, create a passkey and sign in with no password.

1. On the Android test device (fully managed since Exercise 4.5), open Microsoft Authenticator. User1 appears in grey: the account is there for single sign-on only, not for MFA.
2. On CL3, open Edge as User1 and go to `aka.ms/mfasetup` (Security info). Skip the passkey suggestion, choose **Add sign-in method** → **Microsoft Authenticator** and scan the QR code with Authenticator on the test device. User1 turns white and displays a 6-digit code.
3. Back on the test device, open Authenticator → User1 → **Enable phone sign-in** and complete the steps.
4. Still in Authenticator → User1, select **Create a passkey**. When Android asks to allow Microsoft Authenticator as a passkey provider (Settings → Passwords, passkeys and accounts), allow it.
5. On CL3, open an InPrivate window, go to `myaccount.microsoft.com` and enter User1. Cancel the passkey offer from Windows, choose **Approve a request on my Microsoft Authenticator app** and confirm the number on the test device.

### Checkpoint

- [ ] Authenticator shows phone sign-in and a passkey for User1
- [ ] Security info lists both Microsoft Authenticator and the passkey
- [ ] You reached My Account on CL3 without typing a password

### Good to know

- **Device-bound:** the passkey in Authenticator stays on this device and doesn't sync. Synced passkeys from iCloud Keychain, Google Password Manager or third-party providers such as 1Password have been generally available in Entra ID since March 2026; passkey profiles control them.
- **Why phone sign-in here:** using the phone's passkey from CL3 requires Bluetooth on both devices (cross-device sign-in). The VM has none, so Windows falls back to a USB security key.
- **No Create a passkey?** Then the **Passkey (FIDO2)** method isn't enabled for User1 in Entra ID → Authentication methods.
- **Several tenants:** a single Authenticator can hold accounts from more than one tenant.

**Background:** Passwordless methods resist phishing, or at least password theft. A passkey is bound to the site it signs in to, so a fake site can't use it.
