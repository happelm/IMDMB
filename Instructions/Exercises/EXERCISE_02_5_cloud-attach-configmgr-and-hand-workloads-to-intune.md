---
redirect_from:
  - /Instructions/Labs/LAB_02_5_co-management.html
title: 'Exercise 2.5 – Cloud attach ConfigMgr and hand workloads to Intune'
lab:
    title: 'Exercise 2.5 – Cloud attach ConfigMgr and hand workloads to Intune'
    module: 'Day 2 – Managing Windows devices'
---

# Exercise 2.5 – Cloud attach ConfigMgr and hand workloads to Intune

**Estimated time:** 30 minutes

**Goal:** Attach the Configuration Manager site to the cloud and give every co-management workload to Intune, so that Intune policies reach CL1 and CL2 too.

1. Start with the symptom. In the Entra admin center under Devices → All devices, CL1 and CL2 report MDM **Microsoft Configuration Manager**; in the Intune admin center under Devices → Windows, their compliance reads **ConfigMgr**. Intune policies arrive on CL3 only.
2. Connect to the SCCM VM, open the Configuration Manager console, go to Administration → Cloud Services → **Cloud Attach** and select **Configure Cloud Attach** in the ribbon.
3. In the wizard, pick **Azure Public Cloud**, select **Sign In** and use the Global Administrator. Keep **Use default settings (recommended)**, select **Next**, confirm the app registration with **Yes** and finish the wizard.
4. Under Cloud Attach, open the properties of **CoMgmtSettingsProd**, go to **Workloads**, slide every workload to **Intune** and select **Apply**.
5. On CL1, open **Configuration Manager** in Control Panel and run **Machine Policy Retrieval & Evaluation Cycle** from the Actions tab. Once the new workloads arrive, the co-management capabilities value on the General tab increases.

### Checkpoint

- [ ] Cloud Attach lists `CoMgmtSettingsProd` with every workload on Intune
- [ ] Intune no longer reports **ConfigMgr** as compliance for CL1 and CL2

### Good to know

- **License for the wizard:** the account from step 3 needs an Intune license, otherwise the wizard aborts.
- **Default settings:** Cloud Attach enrolls eligible clients into co-management, but every workload stays with Configuration Manager. Only step 4 moves them to Intune.
- **Duplicates:** after tenant attach, Intune may list CL1 and CL2 twice for a while. The records merge on their own – leave them alone.

**Background:** With co-management, Configuration Manager and Intune manage the same Windows device side by side. Every workload has exactly one owner, which lets you move workloads one at a time.
