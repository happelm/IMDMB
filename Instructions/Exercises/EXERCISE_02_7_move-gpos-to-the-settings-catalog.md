---
redirect_from:
  - /Instructions/Labs/LAB_02_7_group-policy-analytics.html
title: 'Exercise 2.7 – Move GPOs to the settings catalog'
lab:
    title: 'Exercise 2.7 – Move GPOs to the settings catalog'
    module: 'Day 2 – Managing Windows devices'
---

# Exercise 2.7 – Move GPOs to the settings catalog

**Estimated time:** 30 minutes

**Goal:** Run two GPOs through Group Policy analytics, migrate the settings Intune supports into a settings catalog policy and find out where the limits are.

1. On DC1, open Group Policy Management, select `GPO-01` → **Save Report** and save it as XML. Repeat for `GPO-02`.
2. Bring both XML files over to the vLab host using the RDCMan clipboard.
3. In the Intune admin center, go to Devices → Manage devices → **Group Policy analytics**, select **Import** and upload both XML files.
4. Open the `GPO-01` report. Roughly half of its settings are supported – the SmartScreen settings are, the PUA setting isn't.
5. On `GPO-01`, choose **Migrate**, pick the supported settings and create the settings catalog policy `Win Migrated Defender Settings`. **Don't assign it** – it serves as your template.
6. Look up `Win Migrated Defender Settings` under Devices → Configuration: it is an ordinary settings catalog policy that you can edit.
7. Open the `GPO-02` report. Preferences and firewall settings are not supported.

### Checkpoint

- [ ] Group Policy analytics lists both GPOs, each with an MDM support percentage
- [ ] `Win Migrated Defender Settings` exists and has no assignment

### Good to know

- **What stays behind:** firewall rules don't migrate – they go into an Endpoint security firewall policy. Group Policy preferences have no CSP whatsoever.

**Background:** A 1:1 GPO migration carries old decisions into the cloud. Let the report help you decide what you still need.
