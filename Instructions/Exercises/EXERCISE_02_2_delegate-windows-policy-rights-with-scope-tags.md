---
redirect_from:
  - /Instructions/Labs/LAB_02_2_roles-and-permissions.html
title: 'Exercise 2.2 – Delegate Windows policy rights with scope tags'
lab:
    title: 'Exercise 2.2 – Delegate Windows policy rights with scope tags'
    module: 'Day 2 – Managing Windows devices'
---

# Exercise 2.2 – Delegate Windows policy rights with scope tags

**Estimated time:** 15 minutes

**Goal:** Let a group of admins manage policies for Windows devices only – using a built-in Intune role together with a scope group and a scope tag.

1. In the Intune admin center, go to Tenant administration → Roles → All roles, open **Policy and Profile Manager** → Permissions and review what the role is allowed to do.
2. In **Policy and Profile Manager**, go to Assignments and select **Assign**:

   | Setting | Value |
   |---|---|
   | Name | `Cloud Users - Policy and Profile Managers for all Windows Devices` |
   | Admin groups | `Cloud Users` |
   | Scope groups | `All Windows 11 Devices` |
   | Scope tags | `Default` |

3. Switch to the Entra admin center, look up **Intune Administrator** under Roles & admins and compare it with the Intune role from step 1.

### Checkpoint

- [ ] **Policy and Profile Manager** → Assignments lists the new assignment
- [ ] You can tell admin group, scope group and scope tag apart

### Good to know

- **Built-in roles are fixed:** you can't edit them. **Duplicate** a built-in role and change the copy instead.
- **Scope group vs. scope tag:** the scope group defines which users and devices an admin can target; the scope tag defines which objects (policies, apps, devices) the admin can see. Objects without a tag carry the tag `Default`.

**Background:** An Entra role such as Intune Administrator applies to the whole tenant. An Intune role with scope groups and scope tags narrows an admin down to a subset of the devices.
