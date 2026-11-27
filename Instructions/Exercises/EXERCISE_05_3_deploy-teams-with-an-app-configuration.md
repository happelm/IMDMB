---
redirect_from:
  - /Instructions/Labs/LAB_05_3_ios-apps.html
title: 'Exercise 5.3 – Deploy Teams with an app configuration'
lab:
    title: 'Exercise 5.3 – Deploy Teams with an app configuration'
    module: 'Day 5 – Managing iOS devices'
---

# Exercise 5.3 – Deploy Teams with an app configuration

**Estimated time:** 25 minutes

**Goal:** Add Microsoft Teams from the App Store and attach an app configuration to it.

1. In the Intune admin center, go to Apps → iOS/iPadOS → Create → **iOS store app**, choose **Search the App Store** and pick **Microsoft Teams**. Name, logo and minimum OS are filled in for you. On the assignment page, note the filters and the **VPN** column for per-app VPN, then create the app with no assignment.
2. Under Apps → Configuration → Create → **Managed apps**, create the policy `iOS Teams Config` for **Microsoft Teams**. Teams offers no configuration designer, so enter the key from the Learn article [Manage Teams for iOS and Android](https://learn.microsoft.com/intune/app-management/configuration/configure-teams-mobile):

   | Name | Value |
   |---|---|
   | `com.microsoft.teams.chat.notifications.IntuneMAMOnly` | `1` |

   Create it with no assignment.

### Checkpoint

- [ ] Apps → iOS/iPadOS lists Microsoft Teams
- [ ] `iOS Teams Config` exists and contains the notification key

### Good to know

- **Notification key:** it works hand in hand with **Org data notifications = Block org data** in an app protection policy (Exercise 5.4). A locked iPhone then shows "You have a new message" in place of the chat text.
- **Managed apps vs. managed devices:** a **Managed apps** configuration policy goes to users and reaches the app through the Intune App SDK – on enrolled and unenrolled devices, however the app was installed. A **Managed devices** policy only covers apps Intune deployed to an enrolled device. Managed apps fetch their configuration every 30 minutes when an app protection policy is assigned, otherwise every 720 minutes.
- **Keys:** app configuration keys are case sensitive. Outlook and Edge come with their own keys and a designer; for most other apps, take the keys from their documentation.
- **No Apple Account on the device:** corporate devices without an Apple Account receive App Store apps through **Apps and Books** in Apple Business and an Apple VPP token (trainer demo). With device licensing, the device needs no Apple Account.

**Background:** iOS store apps need a user's Apple Account, VPP apps don't. App configuration controls how an app behaves without touching the device.
