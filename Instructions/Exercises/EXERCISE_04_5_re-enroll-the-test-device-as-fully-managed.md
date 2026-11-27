---
redirect_from:
  - /Instructions/Labs/LAB_04_5_fully-managed-devices.html
title: 'Exercise 4.5 – Re-enroll the test device as fully managed'
lab:
    title: 'Exercise 4.5 – Re-enroll the test device as fully managed'
    module: 'Day 4 – Android and compliance'
---

# Exercise 4.5 – Re-enroll the test device as fully managed

**Estimated time:** 120 minutes

**Goal:** Convert the BYOD test device into a corporate-owned fully managed device (COBO) by QR code – with a naming template, enrollment time grouping, compliance, restrictions behind a filter and corporate apps.

## Prepare the enrollment

1. In the Entra admin center under Groups → New group, create the security group `All Android COBO Devices` with membership type **Assigned**. Under **Owners**, add the service principal **Intune Provisioning Client** (some tenants list it as **Intune Autopilot ConfidentialClient**).
2. In the Intune admin center, go to Devices → Enrollment, open the **Android** tab, select **Corporate-owned, fully managed user devices** and create a profile:

   | Setting | Value |
   |---|---|
   | Name | `AE COBO` |
   | Token type | Corporate-owned, fully managed (default) |
   | Apply device name template | Yes |
   | Device name template | `{% raw %}{{DEVICETYPE}}-{{SERIALLAST4DIGITS}}{% endraw %}` |
   | Device group | `All Android COBO Devices` |

3. In the profile, open **Token** to see the token and the QR code. Leave this page open.

## Retire and enroll

4. In the Intune admin center under Devices → Android, select your BYOD device and choose **Retire**. The work profile vanishes from the phone.
5. On the Android test device, go to Settings → General management → Reset → **Factory data reset** and confirm with the PIN. Do this on the test device only – never on your own phone.
6. On the welcome screen, tap the same spot roughly ten times until the QR code reader opens (on Samsung, pick the language first). Scan the QR code of **your** `AE COBO` profile – the Intune QR code, not one you made yourself.
7. Connect to Wi-Fi and go through the setup: *Your organization manages this phone* → *This device isn't private* → accept. Sign in as User1. Microsoft Intune and Microsoft Authenticator install first, followed by the apps assigned earlier (Outlook, Edge, LinkedIn).

## Compliance and restrictions

8. So far the device has no PIN and there is no compliance policy for corporate devices. Under Devices → Compliance → Create policy, choose Android Enterprise → **Fully managed, dedicated, and corporate-owned work profile** and create the policy `AE CO Basic Compliance`:

   | Setting | Value |
   |---|---|
   | Rooted devices | Block |
   | Require a password to unlock mobile devices | Require |
   | Required password type | At least numeric |
   | Minimum password length | 4 |
   | Mark device noncompliant | Immediately |

   Assign it to `Cloud Users`.
9. As soon as the phone reports noncompliant, open the Intune app → your device, set a PIN (`1234`) and check the status again. Once the device is compliant, Outlook opens.
10. Under Tenant administration → Assignment filters → Create → **Managed devices**, choose platform **Android Enterprise** and create the filter `AE COBO` with the rule **deviceManagementType Equals Corporate-owned fully managed**:

    ```text
    (device.deviceManagementType -eq "Corporate-owned fully managed")
    ```

    Your phone appears in the preview.
11. Under Devices → Configuration → Create → Android Enterprise → Templates, pick **Device restrictions** from the section **Fully managed, dedicated, and corporate-owned work profile** and create the profile `AE CO Device Restrictions`:

    | Setting | Value |
    |---|---|
    | Date and Time changes | Block |
    | USB file transfer | Block |
    | Locate device | Allow |

    **Don't** fill in **Factory reset protection emails** – a lab phone that carries someone else's Google account can't be set up again. Assign the profile to `All Android Devices` with the filter `AE COBO` (**Include**) and confirm the group after saving.

## Apps and contacts

12. Under Apps → Android → Create → **Line-of-business app**, upload `C:\Scripts\intunepro.apk` and assign it as **Required** to `Cloud Users`.
13. Under Apps → Android → Create → **Android Enterprise system app**, enter:

    | Setting | Value |
    |---|---|
    | App name | `Samsung Gallery` |
    | Publisher | `Samsung` |
    | Package name | `com.sec.android.gallery3d` |

    Assign it as **Required** to `Cloud Users`. Intune doesn't install anything here – it switches on the hidden gallery app.
14. On CL3, signed in as User1, copy `C:\Scripts\DemoOutlookContacts.csv` to `C:\Temp`. In Outlook on the web, go to People → **Import contacts** and select the CSV. The contacts appear in the phone's Contacts app.
15. Finally, open your phone in the Intune admin center and run **Locate device**.

### Checkpoint

- [ ] The phone is called `<device type>-<last 4 digits of the serial>`, with ownership **Corporate** and a fully managed OS entry
- [ ] Right after enrollment, the phone is a member of `All Android COBO Devices`
- [ ] With the PIN set, `AE CO Basic Compliance` reports compliant
- [ ] `AE CO Device Restrictions` reports **Succeeded**, and date and time are locked on the phone
- [ ] Intune Pro and the Samsung Gallery are installed, and Contacts holds the imported contacts
- [ ] **Locate device** puts the phone on the map

## Optional

- Recreate the trusted root certificate for fully managed devices (`AE CO Fastlane PKI Root Certificate`) from the `.cer` of Exercise 4.3.
- Under Devices → Configuration → Create → Android Enterprise → **Wi-Fi** (fully managed), create the profile `AE CO Fake WiFi` with type **Basic**, security **WPA pre-shared key** and any SSID and key.

### Good to know

- **Enrollment time grouping:** the device joins the group while it enrolls, so apps and policies show up at once. It requires a static group owned by the Intune Provisioning Client, covers new enrollments only and doesn't work with the staging token. Failures are listed under Devices → Monitor → **Enrollment time grouping failures**. If your tenant lacks the service principal, Learn explains how to add it with PowerShell.
- **APK upload:** a line-of-business APK can be uploaded directly only for fully managed and dedicated devices. Corporate-owned work profile and personal devices need a **private app** in Managed Google Play.
- **System apps:** an Android Enterprise system app can't live alongside the same app from Managed Google Play, and it can't be edited later – a typo means delete and recreate. A package name viewer app on a reference device tells you the package names.
- **Filter on what doesn't change:** filters on the enrollment profile name break once the profile is renamed, because enrolled devices keep the old name. `deviceManagementType` stays the same.
- **Keep it enrolled:** Day 5 closes with a passkey on this phone.

**Background:** On a fully managed device, the whole phone belongs to IT – wipe, locate, system apps, USB and date settings. In return, the user gets no private profile.
