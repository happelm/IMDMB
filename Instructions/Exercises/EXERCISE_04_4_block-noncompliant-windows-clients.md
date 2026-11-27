---
redirect_from:
  - /Instructions/Labs/LAB_04_4_windows-compliance-policy.html
title: 'Exercise 4.4 – Block noncompliant Windows clients'
lab:
    title: 'Exercise 4.4 – Block noncompliant Windows clients'
    module: 'Day 4 – Android and compliance'
---

# Exercise 4.4 – Block noncompliant Windows clients

**Estimated time:** 30 minutes

**Goal:** Count devices without a compliance policy as noncompliant, create one Windows compliance policy and see `CA-001` block a Windows client.

1. In the Intune admin center, go to Devices → Compliance → **Compliance policy settings** and set:

   | Setting | Value |
   |---|---|
   | Mark devices with no compliance policy assigned as | Not compliant |
   | Compliance status validity period (days) | 7 |

2. Under Devices → Compliance → Create policy, choose **Windows 10 and later** and create the policy `Win Basic Compliance`:

   | Setting | Value |
   |---|---|
   | Device Health → Require BitLocker | Require |
   | Device Health → Require Secure Boot to be enabled on the device | Require |
   | Device Security → Firewall | Require |
   | Device Security → Trusted Platform Module (TPM) | Require |
   | Device Security → Antivirus | Require |
   | Device Security → Microsoft Defender Antimalware | Require |
   | Device Security → Real-time protection | Require |
   | Actions for noncompliance → Mark device noncompliant | Immediately |

   The password settings under System Security stay empty. Assign the policy to `Cloud Users`.
3. Give the evaluation time. Without BitLocker, CL1 and CL2 end up **Not compliant**; CL3 and CL4 end up **Compliant**.
4. On CL3, open `office.com` and Outlook – both work. On CL1, `CA-001` blocks the same apps. Select **Check compliance**: Software Center (co-managed) or the Company Portal reports that BitLocker isn't enabled.

### Checkpoint

- [ ] CL1 and CL2 are noncompliant, with BitLocker as the reason
- [ ] CL3 and CL4 are compliant, and Office opens on CL3
- [ ] On CL1, Office is blocked

### Good to know

- **Separate the urgent from the slow:** don't mix 0-day settings with settings that need time. **Security intelligence up-to-date** in a policy that marks devices noncompliant immediately locks users out after every missed signature update – give it a second policy with a grace period and notifications.
- **Local accounts only:** the password settings under System Security cover local accounts only. Entra ID accounts take their password rules from Entra ID, Active Directory accounts from AD.
- **Static OS version:** **Minimum OS version** doesn't move by itself – raise it after every update cycle.
- **User or device groups:** this course assigns compliance policies to user groups. Shared devices without a primary user need device groups.

**Background:** The default, **Mark devices with no compliance policy assigned as Compliant**, waves every device without a policy through Conditional Access. **Not compliant** closes that gap.
