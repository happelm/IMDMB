---
redirect_from:
  - /Instructions/Labs/LAB_01_2_add-your-custom-domain.html
title: 'Exercise 1.2 – Verify your domain and create the DNS records'
lab:
    title: 'Exercise 1.2 – Verify your domain and create the DNS records'
    module: 'Day 1 – Identity first'
---

# Exercise 1.2 – Verify your domain and create the DNS records

**Estimated time:** 30 minutes

**Goal:** Bring the third-level domain from the trainer (for example `i44.mslab.live`) into your tenant, prove that you own it and publish every DNS record Microsoft 365 and Intune need.

**Background:** The synced users in Exercise 1.3 need a verified domain for their UPNs. Mail and device registration under your own domain depend on these records too.

1. Entra admin center → Entra ID → Domain names → **Add custom domain**: add your domain and note the TXT value.
2. On your lab host, open the ClouDNS panel `https://panel.cloudns.com` – it only accepts connections from the public IPs of the lab hosts. The trainer gives you the sign-in.
3. ClouDNS panel → **Add new** → **Master Zone**: enter only your domain → **Create**. Wait until the zone is listed (2–3 minutes).
4. In your zone → **Add new record** → type **TXT**: paste the value from Entra ID into **Points to** and save. Wait 1–2 minutes, then select **Verify** in Entra ID.
5. Microsoft 365 admin center → Settings → Domains (**Show all**) → your domain (status **Incomplete setup**) → **Continue setup**.
6. Create the records the wizard shows: MX, CNAME `autodiscover` and the SPF TXT record. Under **Advanced options** select **Intune and Mobile Device Management for Microsoft 365** and create both CNAMEs:

   | Host | Points to |
   |---|---|
   | `enterpriseregistration` | `enterpriseregistration.windows.net` |
   | `enterpriseenrollment` | `enterpriseenrollment-s.manage.microsoft.com` |

7. Finish the wizard.

### Checkpoint

- [ ] The Entra admin center lists your domain as **Verified**
- [ ] The Microsoft 365 admin center lists it as **Healthy**

### Good to know

- **Shared panel:** every participant's zone is visible in ClouDNS – edit yours only.
- **Host field:** leave it empty for MX and TXT records, ClouDNS adds the zone name on its own. Entering `i44` creates `i44.i44.mslab.live`.
- **The `-s`:** it belongs to the target (`enterpriseenrollment-s`), not to the host name.
- **CNAME auto-discovery:** only MDM-only enrollment uses it – the user enters an email address and Windows looks up the enrollment server. Microsoft is ending this lookup for Windows MDM-only enrollment. Entra join with automatic enrollment works without the record.
- **Verification fails:** DNS needs a few minutes. Wait and select **Verify** again instead of removing and re-adding the domain.
