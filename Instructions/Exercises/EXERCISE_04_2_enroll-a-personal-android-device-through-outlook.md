---
redirect_from:
  - /Instructions/Labs/LAB_04_2_byod-with-a-work-profile.html
title: 'Exercise 4.2 – Enroll a personal Android device through Outlook'
lab:
    title: 'Exercise 4.2 – Enroll a personal Android device through Outlook'
    module: 'Day 4 – Android and compliance'
---

# Exercise 4.2 – Enroll a personal Android device through Outlook

**Estimated time:** 75 minutes

**Goal:** Get web enrollment, compliance, Conditional Access and an Outlook configuration ready first. Then User1 enrolls the Android test device as a personal device – because Outlook insists on it.

## Prepare the tenant

1. In the Intune admin center, go to Devices → Enrollment, open the **Android** tab and select **Personally owned devices with a work profile**. Turn on **Use web enrollment for all users enrolling into Android personally owned work profile management** and save.
2. Under Devices → Compliance → Create policy, choose Android Enterprise → **Personally owned work profile** and create the policy `AE BY Basic Compliance`:

   | Setting | Value |
   |---|---|
   | Device Health → Rooted devices | Block |
   | System Security → Require a password to unlock mobile devices | Require |
   | System Security → Password complexity | Low |
   | Actions for noncompliance → Mark device noncompliant | Immediately |

   Assign it to `Cloud Users`.
3. In the Entra admin center under Conditional Access → Create new policy, create `CA-001 Office 365 Only for Intune Enrolled Devices`:

   | Setting | Value |
   |---|---|
   | Users | include `Cloud Users` |
   | Target resources | Office 365 |
   | Conditions | none |
   | Grant | Require device to be marked as compliant |
   | Enable policy | On |

4. Back in the Intune admin center, go to Apps → Android → Create → **Managed Google Play app**, search for **Microsoft Outlook**, pick it and choose **Select**. Nothing seems to happen – select **Sync** and refresh until Outlook appears in the list. Assign it as **Required** to `Cloud Users`.
5. Under Apps → Configuration → Create → **Managed devices**, create the policy `AE BY-CO Outlook Config` for platform **Android Enterprise**, profile type **All profile types** and targeted app **Microsoft Outlook**. In the configuration designer, set:

   | Setting | Value |
   |---|---|
   | Configure email account settings | Yes |
   | Authentication type | Modern authentication |
   | Username attribute from Microsoft Entra ID | User principal name |
   | Email address attribute from Microsoft Entra ID | Primary SMTP address |
   | Allow only work or school accounts | Enabled |
   | Save contacts | On |
   | Connected apps | On |

   Under Permissions → Add, set **Contacts (read)** and **Contacts (write)** to **Auto grant**. Assign the policy to `Cloud Users`.
6. Switch on the Android test device and connect it to Wi-Fi. Hold off on the screen lock – you want to see the compliance prompt.

## Enroll as the user

7. On the Android test device, open Outlook (preinstalled on Samsung devices; otherwise get it from Google Play) and add User1. Conditional Access blocks the sign-in – select **Get started**.
8. Go through the setup: first the work profile is created, then a checklist asks you to set a screen lock, install the work apps and register the device. Several sign-in prompts are normal, as there is no single sign-on before registration. On the test device, use the PIN `1234`.
9. Switch to the **Work** tab, start Outlook there, select **Add account** for the account already shown and open the mailbox.

### Checkpoint

- [ ] `CA-001` blocks the first sign-in in Outlook
- [ ] Intune shows the device with ownership **Personal** and compliance **Compliant**
- [ ] Outlook, Microsoft Intune and Microsoft Authenticator appear on the **Work** tab
- [ ] Outlook in the work profile opens User1's mailbox with no account typed in

### Good to know

- **No way back:** web enrollment applies to the whole tenant and **can't be turned off** again. Devices enrolled earlier keep the old method until a **Move to Android Management API** profile moves them (see the Day 4 notes).
- **Which password setting:** use **Require a password to unlock mobile devices** under System Security rather than the work profile password. Device and work profile share one lock by default; require only the work profile password and only the work profile asks for a PIN.
- **Complexity levels:** **Password complexity Low** accepts repeating or ordered PINs such as `1234`. **Medium** requires at least 4 characters and blocks repeating and ordered PINs; **High** requires at least 8 (6 for alphabetic or alphanumeric).
- **Conditional Access in production:** keep your break-glass accounts out of every Conditional Access policy and begin in **Report-only**.
- **Licenses:** Microsoft Outlook needs no license count on Android – Managed Google Play apps show 0 licenses.

**Background:** Enroll first and you miss how Conditional Access drives the enrollment. This order mirrors how most BYOD users meet Intune in real life: through an app that refuses to work.
