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

1. Start in the Entra admin center under Entra ID → Domain names: select **Add custom domain**, enter your domain and keep the TXT value at hand.
2. Open `https://panel.cloudns.com` on the lab host and sign in with the credentials from the trainer. The panel accepts connections only from the public IPs of the lab hosts.
3. Create the zone: **Add new** → **Master Zone**, type nothing but your domain, then **Create**. The zone appears in the list after 2–3 minutes.
4. Inside the zone, choose **Add new record** of type **TXT**, put the value from Entra ID into **Points to** and save. After 1–2 minutes, go back to Entra ID and select **Verify**.
5. Switch to the Microsoft 365 admin center: Settings → Domains → **Show all**, open your domain (it says **Incomplete setup**) and select **Continue setup**.
6. Add the records the wizard lists – MX, the CNAME `autodiscover` and the SPF TXT record. Then open **Advanced options**, select **Intune and Mobile Device Management for Microsoft 365** and add both CNAMEs:

   | Host | Points to |
   |---|---|
   | `enterpriseregistration` | `enterpriseregistration.windows.net` |
   | `enterpriseenrollment` | `enterpriseenrollment-s.manage.microsoft.com` |

7. Complete the wizard.

### Checkpoint

- [ ] The Entra admin center lists your domain as **Verified**
- [ ] The Microsoft 365 admin center lists it as **Healthy**

### Good to know

- **Shared panel:** every participant's zone is visible in ClouDNS – edit yours only.
- **Host field:** leave it empty for MX and TXT records, ClouDNS adds the zone name on its own. Entering `i44` creates `i44.i44.mslab.live`.
- **The `-s`:** it belongs to the target (`enterpriseenrollment-s`), not to the host name.
- **CNAME auto-discovery:** only MDM-only enrollment uses it – the user enters an email address and Windows looks up the enrollment server. Microsoft is ending this lookup for Windows MDM-only enrollment. Entra join with automatic enrollment works without the record.
- **Verification fails:** DNS needs a few minutes. Wait and select **Verify** again instead of removing and re-adding the domain.
