# Emerging and unconfirmed threats

A living watchlist for threats to financial organizations that are new, fast-moving, or not yet firmly attributed.
It is updated after the v1.0 release. Check the "Last checked" date on each entry before relying on it.

## How to read this file

Attribution is hard, and early reports are often wrong. Every entry carries a confidence label:

| Label | Minimum evidence |
|---|---|
| **Confirmed** | A T1 source attributes the activity, or two independent T2 sources agree. |
| **Likely** | One T1 or T2 source, plus one independent source of any tier. |
| **Unconfirmed** | Only T3/T4 sources, at least two of them independent. Treat it as a warning, not a fact. |

Tiers (T1 to T4) and the independence rule are defined in `sources.md`.

Housekeeping:
- Re-check every entry every 30 days.
- If an entry gets no new corroboration within 90 days, move it to the Archive with a note.
- If later evidence contradicts an entry, keep it, mark it **Retracted**, and say why. Corrections in public are part of learning in public.
- No victim names. Sectors, regions and patterns only.

---

## Entry template

### [Name used in reporting] (aliases: ...)

- **Confidence:** Confirmed / Likely / Unconfirmed
- **First reported:** YYYY-MM-DD
- **Last checked:** YYYY-MM-DD
- **What is reported:** one or two sentences, in your own words.
- **Targets:** sectors and regions (no organization names).
- **How it gets in:** techniques in plain words, with ATT&CK IDs once checked on attack.mitre.org.
- **What defenders can check:** the log source and the signal (for example, "identity provider sign-in logs: burst of MFA prompts for one user from a new ASN").
- **Sources:**
  1. [Tier] Title, publisher, date, link
  2. [Tier] Title, publisher, date, link
- **Open questions:** what is still unknown or disputed.

---

## Active entries

Last checked: 21 December 2026. Re-check due: 8 January 2027.

### Storm-3358 (AI-agent intrusions at lenders and payment firms)

- **Confidence:** Confirmed
- **First reported:** 2026-11-06
- **Last checked:** 2026-12-21
- **What is reported:** Microsoft tracks Storm-3358 as a Cambodia-based, financially motivated intrusion cluster that began using the ARTEX framework against financial organizations in October 2026. Separately, a Flare researcher recovered the group's AI agent's own working logs from an exposed server: the agent broke into lenders and payment firms and changed payout settings, while human operators chose targets, supplied payout accounts and decided when money moved.
- **Targets:** Mainly financial organizations in Southeast Asia, plus a smaller number of large financial organizations elsewhere (Microsoft). The recovered logs also mention lenders and payment firms in India, Nigeria, Mexico and Brazil, and an African bank group (Flare). No victim names here.
- **How it gets in:** Scanning internet-facing systems (T1595.002) and exploiting web flaws such as server-side request forgery and anonymous file upload (T1190), then remote access tools for persistence. The end goal is moving money (T1657).
- **What defenders can check:** Web and WAF logs for SSRF patterns and unexpected file uploads; payout configuration logs for changed payout destinations or switched-off approval rules; first payouts to new accounts whose holder name was never verified.
- **Sources:**
  1. [T2] Microsoft Threat Intelligence, "ARTEX abuse expands as cybercriminals target financial sector", Microsoft Security Blog, 6 Nov 2026 (republished copy: https://thewindowsupdate.com/2026/11/06/artex-abuse-expands-as-cybercriminals-target-financial-sector/)
  2. [T2] Jon DiMaggio, Flare, "Meet LOLA: the AI agent that ran Storm-3358's ARTEX-driven bank intrusions", 17 Dec 2026: https://flare.io/learn/resources/blog/lola-ai-agent-storm-3358-artex-driven-bank-intrusions (copy: https://securityboulevard.com/2026/12/meet-lola-the-ai-agent-that-ran-storm-3358s-artex-driven-bank-intrusions/)
- **Open questions:** The money figures come from the group's own records and were not verified with victims. The researcher cannot tell whether the files cover the whole group or one cell.

### AI-driven intrusions across the financial sector (Group-IB, "Heist on Autopilot")

- **Confidence:** Likely (the counts come from one vendor; the trend is supported by the Storm-3358 entry above)
- **First reported:** 2026-12-10
- **Last checked:** 2026-12-21
- **What is reported:** Group-IB counted AI-driven intrusions reaching 54 financial organizations between August and early December 2026, up from one in the first half of the year. Since September, three financially motivated groups reached 10 banks and 16 payment companies; Group-IB confirmed compromise at 6 banks and 9 payment companies. It also counts about 12,500 internet-facing servers running AI attack frameworks.
- **Targets:** Banks, payment companies and lenders. Group-IB names no regions.
- **How it gets in:** The weaknesses the tools check automatically: forgotten servers, unpatched devices, accounts without two-factor authentication (T1190, T1078), and payment API keys without limits.
- **What defenders can check:** An inventory of everything exposed to the internet; payment API keys used from unexpected servers or above normal volumes; fraud and security alerts reviewed together, by people allowed to stop payouts.
- **Sources:**
  1. [T2] Group-IB press release and report "Heist on Autopilot", 10 Dec 2026: https://www.group-ib.com/media-center/press-releases/ai-agent-financial-data-breach/
  2. Corroborates the trend, not the counts: the two sources in the Storm-3358 entry above.
- **Open questions:** All counts are Group-IB's own. The page does not explain how the 54 organizations relate to the 26 banks and payment companies.

### Mirax (Android device-takeover malware aimed at banking customers)

- **Confidence:** Confirmed for the malware; Likely for the Middle East and Africa campaign (one vendor)
- **First reported:** March 2026 (tracked by Cleafy since then); Middle East and Africa campaign reported November 2026
- **Last checked:** 2026-12-21
- **What is reported:** Mirax is an Android remote access trojan sold to a small number of affiliates as private malware-as-a-service. Once the victim grants Accessibility rights, operators can read the screen, intercept SMS codes, capture the lock-screen PIN and drive the victim's real banking app. Overlay templates are pushed from the attacker's server after install, and a built-in proxy makes the attacker's traffic come from the victim's phone. Group-IB confirmed thousands of infected phones of retail banking customers in the Middle East, Turkey and Africa (META) between March and September 2026, with more than 20 banks and wallets targeted and estimated losses in the millions of US dollars. Cleafy reported campaigns in Europe, spread through ads for fake sports streaming apps.
- **Targets:** Retail banking and wallet customers. Group-IB does not name the META countries.
- **How it gets in:** Ads inside or for streaming apps lead to a dropper installed outside the official store. Then accessibility abuse (T1453), overlays (T1417.002), SMS interception (T1636.004), remote control (T1663) and injected taps in the banking app (T1516). (Our mapping.)
- **What defenders can check:** In the banking app's device signals, accessibility services, screen sharing or remote control active during a transfer; transfers from the customer's own device to new payees at unusual amounts. See mobile banking control M-C4 and Scenario 3.
- **Sources:**
  1. [T2] Group-IB Threat Intelligence, Mirax device takeover research, Nov 2026: https://www.group-ib.com/blog/mirax-android-device-takeover-rat/
  2. [T2] Cleafy, "Mirax Android RAT: when banking trojans become residential proxies", 2026: https://www.cleafy.com/insights/mirax-android-rat-banking-trojan-residential-proxy
- **Open questions:** Which META countries were hit. Whether the Middle East and European campaigns are run by the same affiliates.

### ExfilSquad (data extortion through misconfigured Microsoft Power Pages)

- **Confidence:** Confirmed
- **First reported:** 2026-07-26 (leak site online)
- **Last checked:** 2026-12-21
- **What is reported:** A data extortion group that takes data from Microsoft Dynamics 365 environments through misconfigured Power Pages portals, where table permissions let anonymous visitors read sensitive data through the portal's web API. It threatens to publish the data unless paid. There is no evidence of a software vulnerability; the cause is configuration. Fortra found that the group's data samples support its claims, and found over 10,000 potentially public Power Pages sites.
- **Targets:** Multiple sectors, including financial services (FINRA). Fortra's review of the claimed victims shows government, education and airline organizations.
- **How it gets in:** Anonymous access to an exposed web portal (T1190), bulk reads of business data (T1213), then extortion (T1657).
- **What defenders can check:** Unauthenticated requests to the portal's `/_api/` or `/_odata/` endpoints; bulk or paginated data queries; access to sensitive tables such as contacts, users and emails (FINRA). Any customer-facing portal built on a low-code platform should be checked for anonymous read access.
- **Sources:**
  1. [T1] FINRA, "Cybersecurity Alert: Threat Actors Actively Targeting Financial Services Firms via Microsoft Power Pages Misconfiguration", Aug 2026: https://www.finra.org/rules-guidance/guidance/cybersecurity-alert-threat-actors-targeting-firms-via-microsoft-power-pages
  2. [T2] Fortra FIRE, "ExfilSquad: data extortion group ransoming Microsoft D365 data", 13 Aug 2026: https://www.fortra.com/blog/exfilsquad-data-extortion-group-ransoming-microsoft-d365-data
- **Open questions:** Whether any victims paid. Whether the group has moved on to other low-code platforms.

### UNC6671 (help-desk voice phishing and data extortion, now aimed at finance)

- **Confidence:** Confirmed
- **First reported:** January 2026 (Google); move to finance reported 2026-08-06
- **Last checked:** 2026-12-21
- **What is reported:** A data extortion group that phones employees, often on their personal mobiles, pretending to be the IT help desk running an urgent security change. The victim is sent to a lookalike sign-in page that captures the password and MFA code, and the group then copies data out of Microsoft 365 and Okta with scripts. It hides its tracks by deleting password-reset and security-change notifications. It publishes under several extortion names (BlackFile, then Redact, Pink, Helix and Falcon). Google tracked about $10.7 million in Bitcoin paid to the group's wallets between January and May 2026.
- **Targets:** In July 2026 Google saw it move to private equity firms, financial rating agencies and law firms, chosen for merger and litigation data. Intel 471 separately reported vishing and extortion against US hedge funds and investment managers early in 2026. No victim names here.
- **How it gets in:** Voice phishing (T1566.004), an adversary-in-the-middle sign-in page (T1557), registering its own MFA factor (T1098.005), deleting notification emails (T1070.008), then bulk copying from cloud storage (T1530).
- **What defenders can check:** Identity provider logs: a new MFA factor registered right after failed or abandoned MFA attempts. Microsoft 365 audit logs: bulk file access from scripting user agents. Mailbox audit logs: deleted security notifications. This is Scenario 1's pattern aimed at staff instead of customers; see controls W-C1 and I-C2 and threat I-18.
- **Sources:**
  1. [T2] Google Threat Intelligence Group and Mandiant, "UNC6671 Rebrands: Multi-Brand Vishing Extortion Targets Financial Services and Enterprise Cloud Environments", 6 Aug 2026: https://cloud.google.com/blog/topics/threat-intelligence/unc6671-targets-financial-services-and-enterprise-cloud-environments
  2. [T2] Intel 471, "Follow the Money: The Financial Sector's Threat Landscape in 2026", 10 Sep 2026: https://www.intel471.com/blog/follow-the-money-the-financial-sectors-threat-landscape-in-2026
- **Open questions:** Whether the extortion names are one group or several that share tools (one of them disputes Google's link). Press coverage names targeted firms; this report does not.

### Smishing Triad (SMS phishing that imitates Egyptian payment and postal brands)

- **Confidence:** Confirmed
- **First reported:** 2023 (Resecurity, for the group); Egypt-themed campaigns reported in 2025
- **Last checked:** 2026-12-21
- **What is reported:** A Chinese-speaking group that sells SMS phishing kits as a service. Dark Atlas found a cluster of fake domains imitating Egyptian service providers, including Fawry (payments), Egypt Post and Careem. DeXpose documented Egypt Post-themed text messages in May 2025 that led to a fake site asking for full card details to pay a small delivery fee. Group-IB's September 2026 analysis of one of the group's kits shows how a live operator watches each victim and pushes them through card, OTP and app-confirmation steps in real time.
- **Targets:** Customers of Egyptian payment, postal and delivery brands, among many other countries. Card and OTP theft leads to fraud against the cardholder's bank.
- **How it gets in:** Text messages with links to phishing sites (T1660, Mobile), which capture card data and one-time codes (T1056.003).
- **What defenders can check:** For banks and wallets: card-not-present payments or new wallet enrolments right after an OTP was sent for a different purpose; new lookalike domains for your own brand and for payment brands your customers use. For fintechs: domain monitoring (control I-C1).
- **Sources:**
  1. [T2] Dark Atlas research, reported by Infosecurity Magazine, "Smishing Triad Impersonation Campaigns Expand Globally" (undated page): https://www.infosecurity-magazine.com/news/smishing-triad-campaigns-expand/
  2. [T2] DeXpose, "Smishing Triad Impersonates Egypt Post in Phishing Scam", May 2025: https://www.dexpose.io/egypt-post-impersonation-linked-to-smishing-triad/
  3. Kit mechanics: [T2] Group-IB, "Smish. Click. Drained: Inside the Smishing Triad's Phishing Cockpit", 14 Sep 2026: https://www.group-ib.com/blog/smishing-triad-outsider-jwr/
- **Open questions:** Whether Egyptian banks' own brands are being imitated (none of these sources say so). The Infosecurity article carries no date, and the Dark Atlas advisory itself has not been located.

### Iran-conflict cyber activity against financial organizations (2026)

- **Confidence:** Confirmed for the DDoS wave; Likely for the destructive attacks (one source)
- **First reported:** 2026-03-03
- **Last checked:** 2026-12-21
- **What is reported:** After US and Israeli strikes on Iran on 28 February 2026, pro-Iran hacktivist groups launched DDoS campaigns against government and financial targets across the Middle East. In Radware's count of DDoS claims in the first days, financial services were the second most targeted sector in the region (13.7%). SOCRadar counted 1,583 verified pro-Iran incidents up to 6 April, 144 of them against banks, insurers, exchanges, central banks and regulators in 14 countries; most (about 88%) were DDoS, and SOCRadar reports destructive attacks on financial targets from April.
- **Targets:** Mainly Kuwait, Israel, Jordan and the Gulf states (Radware), plus Europe and Africa (SOCRadar). Egypt is not named in either source.
- **How it gets in:** Mostly network flooding (T1498). Destructive attacks (T1485) and MuddyWater implants were also reported.
- **What defenders can check:** DDoS mitigation capacity for customer-facing channels; a playbook for answering breach claims posted on Telegram; treating ransomware during a conflict as possibly destructive.
- **Sources:**
  1. [T2] Radware, "Retaliatory Hacktivist DDoS Activity Following Operation Epic Fury/Roaring Lion", 3 Mar 2026: https://www.radware.com/security/threat-advisories-and-attack-reports/ddos-activity-following-operation-epic-fury-roaring-lion/
  2. [T2] SOCRadar, "Pro-Iran Cyberattacks on Financial Services: 144 Incidents", 6 Apr 2026: https://socradar.io/blog/pro-iran-cyberattacks-financial-services-144/
- **Open questions:** Whether this level of activity continued after April 2026. Both sources count claims made by the groups themselves, which can be exaggerated.

## Archive

(Entries that expired or were retracted.)
