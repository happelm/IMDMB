---
redirect_from:
  - /Instructions/Labs/LAB_01_4_groups-and-company-portal.html
title: 'Exercise 1.4 – Build device groups and brand the Company Portal'
lab:
    title: 'Exercise 1.4 – Build device groups and brand the Company Portal'
    module: 'Day 1 – Identity first'
---

# Exercise 1.4 – Build device groups and brand the Company Portal

**Estimated time:** 30 minutes

**Goal:** Create the dynamic device groups that later exercises assign to, and give the Company Portal your branding.

Name every object in English and give it a description.

1. In the Entra admin center under Groups → New group, create the security group `All Windows 11 Devices` with membership type **Dynamic Device** and this rule:

   ```text
   (device.deviceOSType -eq "Windows") and (device.deviceOSVersion -startsWith "10.0.2")
   ```

2. Add a second dynamic device group, `All Android Devices`, with this rule:

   ```text
   (device.deviceOSType -startsWith "Android")
   ```

3. You don't need a new user group: user assignments in this course go to `Cloud Users`, the group you synced in Exercise 1.3.
4. In the Intune admin center, open Tenant administration → Customization, select the **Default** policy and edit it:

   | Setting | Value |
   |---|---|
   | Organization name | Your custom domain |
   | Color | Your choice |
   | Logo | `C:\Scripts\FlaneLogo.png` |
   | IT contact | Your choice |
   | Privacy statement URL | Any URL (required) |
   | Hide Remove and Reset buttons on corporate Windows devices | **Yes** |

5. Open the Company Portal website and look at the result.
6. Optional: put Intune admin center → Tenant administration → Terms and conditions next to Entra admin center → Conditional Access → Terms of use and compare the two.

### Checkpoint

- [ ] Both dynamic groups, `All Windows 11 Devices` and `All Android Devices`, exist
- [ ] The **Default** customization is saved and hides Remove and Reset

### Good to know

- **Membership takes time:** dynamic groups are evaluated with a delay, so a new device can take minutes to appear. When timing matters, assign to **All devices** with a filter.
- **Why `10.0.2`:** the prefix matches every Windows 11 build on purpose. Servers report `deviceOSType` as "Windows Server", so `-eq "Windows"` keeps them out.
- **Default policy only:** hiding Remove and Reset works only in **Default**. Further customization policies (up to 25) can target user groups only.
- **Why hide the buttons at all:** a Reset button that users can see will get pressed.
