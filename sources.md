# Sources and claim log

Claim log for "Threats Against Financial Organizations: Egypt and Worldwide (2026)".
Every claim in README.md and threat-model/ must point to an ID here.

Last checked: 21 Dec 2026 (after the independent review).

## Status key

- **OPENED**: the page or PDF was opened and the claim was checked against it.
- **EXCERPT**: only a search excerpt of the page, or a secondary write-up, was read. Open the original before citing.
- **BLOCKED**: could not be opened. Open it yourself.

## Source tiers

| Tier | What counts | How it can be used |
|---|---|---|
| T1 Official | Government, CERT and regulator publications (FBI/IC3, CISA, EG-CERT, CBE, ENISA). ISACs and standards bodies (FS-ISAC, MITRE, FIRST, NIST, PCI SSC, OWASP). | Can support any claim on its own. |
| T2 Research | Vendor threat reports that state their data and method (Verizon DBIR, Sonatype, Positive Technologies, Kaspersky, Zimperium, ANY.RUN, Chainalysis, ESET). A sponsored news piece counts as T2 of its sponsor. | Can support a claim on its own. Write "according to [vendor] data". |
| T3 Reporting | Established security news (The Hacker News, BleepingComputer, The Record, Dark Reading, SecurityWeek, Daily News Egypt, Enterprise). | Dates events and points to the T1/T2 source. Can corroborate. Never the only source in README. |
| T4 Social | LinkedIn, X or Mastodon posts by a named researcher or organization. Not reposts, not anonymous accounts. | Leads only, plus corroboration in emerging.md. Never the only source for anything. |

**Independence rule:** two articles that both repeat the same vendor blog post count as one source. Trace each claim back to whoever saw the data first.

Current sources by tier:
- T1: C01, C01b, C01c, C02, N01 (FBI); A02, A03, A05, A06, A07, A08, H05, N05, M03 (MITRE); F01 to F12 (CBE); D01 (OWASP); O01 (CISA)
- T2: C03, A01, H01, H02, E04, N03 (Verizon); H03, H04, N02 (Sonatype); E01, E02, E03 (Positive Technologies); H07 (Kaspersky); H08 (Zimperium); H06 (ANY.RUN); A04 (Chainalysis); A05 (ESET part); M01 (Microsoft Learn); M02 (Lockheed Martin)
- T3: C04 (news report of the CBE launch announcement)

## How these sources are used

- Several sources below name victim organizations. The report carries no victim names, only counts and patterns.
- Vendor telemetry (Kaspersky, Zimperium, ANY.RUN, Sonatype, Chainalysis) reflects that vendor's own data, and the report says "according to [vendor] data" when it uses it.
- Primary documents are preferred over news coverage. News links are used only to date events or to point to the primary source.
- The CBE document may not be reproduced without the CBE's permission, so the report cites control IDs and pages and describes requirements in its own words.

---

## Intro claims

| ID | Claim | Source and link | Date | Where | Status |
|---|---|---|---|---|---|
| C01 | The FBI warned that criminals repurposed ARTEX, an open-source LLM-driven pentest framework, to automate intrusions from recon to exfiltration. Malicious use since at least Aug 2026. Some intrusions went from initial targeting to privileged access in under three hours. | FBI FLASH-20261113-001, "Threat Overview of ARTEX Autonomous Penetration Testing Framework": https://www.ic3.gov/csa/2026/261113.pdf | 13 Nov 2026 | Summary | OPENED |
| C01b | The same FLASH lists financial services first among targeted sectors. | Same as C01 | 13 Nov 2026 | Sectors section | OPENED |
| C01c | ARTEX operators abused known weaknesses, not novel ones: unsigned SAML assertions, credentials hardcoded in JavaScript bundles, stolen vendor credentials, missing API authentication, and common web flaws (SQLi, SSRF, IDOR). | Same as C01 | 13 Nov 2026 | Technical details | OPENED |
| C02 | The FBI called ARTEX one example of a broader shift toward largely automated attacks, with activity since at least Oct 2026. This PSA does not name finance; the finance link comes from C01b. | FBI PSA I-120526-PSA: https://www.ic3.gov/PSA/2026/PSA261205 | 5 Dec 2026 | Summary | OPENED |
| C03 | Attackers still get in mainly through exposed software and people. In finance: vulnerability exploitation 22%, phishing 20%, credential abuse 15% of breaches; human element in 65%. | Verizon 2026 DBIR Executive Summary: https://www.verizon.com/business/resources/executivebriefs/2026-dbir-executive-summary.pdf | 2026 (data Oct 2024 to Nov 2025) | p. 14 | OPENED |
| C04 | The CBE launched EG-FinCSF v2.0 on 6 Dec 2026 (used in the report only to date the launch). The same coverage said 388 controls, more than 38 international standards and a grace period; **the document itself states none of these** (see F01), so this report does not use them. | Daily News Egypt: https://dailynewsegypt.com/2026/12/06/cbe-launches-second-version-of-egyptian-financial-cybersecurity-framework/ | 6 Dec 2026 | Full article | OPENED (T3, used for dating the launch only) |

## Part 1.1: Who attacks

| ID | Claim | Source and link | Date | Where | Status |
|---|---|---|---|---|---|
| A01 | Most finance breaches are by outsiders (88%) and for money (98%). Espionage is a small share (3%). | Verizon 2026 DBIR Executive Summary (link in C03) | 2026 | p. 14 | OPENED |
| A02 | APT38 is a North Korean state-sponsored group focused on financial operations since at least 2014: banks, crypto exchanges, SWIFT endpoints, ATMs, in at least 38 countries. | MITRE ATT&CK G0082: https://attack.mitre.org/groups/G0082 | v4.0, modified 9 Oct 2026 | Description | OPENED |
| A03 | APT38 gets in through spearphishing (including via LinkedIn), watering holes, and compromised npm packages (T1195.001), records keystrokes (T1056.001), uses poisoned pipeline execution (T1677), and has altered SWIFT records and messages (T1565.001, T1565.002). | Same as A02 | v4.0 | Techniques table | OPENED |
| A04 | Preliminary 2026 figures (January to early December): over $10B in crypto stolen, a record. Suspected North Korea-linked actors stole nearly $8B, about 86% by value, while linked to about 11% of incidents. One exchange hack of $6.4B, attributed to North Korea-linked actors, made up about 65% of the year's losses. The exchange is not named in this report. | Chainalysis, 2027 Crypto Crime Report, stolen funds chapter: https://www.chainalysis.com/blog/2027-crypto-crime-report-stolen-funds/ | 17 Dec 2026 | Summary and body | OPENED. Figures are preliminary |
| A05 | Evilnum is a financially motivated group active since at least 2018 (ATT&CK). It targets fintech companies offering online trading platforms, focusing on technical support staff and account managers, with spearphishing links to ZIP files whose decoys look like customer ID documents and proof-of-address bills (ESET). | MITRE ATT&CK G0120: https://attack.mitre.org/groups/G0120 and ESET research: https://eset.com/blog/en/research/more-evil-deep-look-evilnum-toolset/ | ATT&CK v1.0, modified 31 Jul 2026; ESET 9 Jul 2020 | Description; Targets and Delivery | OPENED. ESET is older than 18 months: used for the group's profile only |
| A06 | MuddyWater is a subordinate element of Iran's Ministry of Intelligence and Security (MOIS). ATT&CK lists finance among the sectors it has targeted in the Middle East. Positive Technologies reported it targeting technology and industrial organizations in Egypt and Israel in 2025. | MITRE ATT&CK G0069: https://attack.mitre.org/groups/G0069 and Positive Technologies Egypt report (link in E01) | ATT&CK v7.0, modified 31 Jul 2026; PT covers 2025 | Description; Threat actors section | OPENED |
| A07 | Scattered Spider is a cybercriminal group active since at least 2022 that expanded to the financial sector in 2023. It relies on social engineering, including impersonating IT and help-desk staff, to bypass MFA. ATT&CK documents MFA request generation (T1621), voice phishing (T1598.004), impersonation (T1684.001), MFA modification (T1556.006), email hiding rules (T1564.008) and financial theft (T1657). | MITRE ATT&CK G1015: https://attack.mitre.org/groups/G1015/ | v3.0, modified 11 Sep 2026 | Description, techniques table | OPENED |
| A08 | ATT&CK for Mobile documents Android banking trojans that use overlays, accessibility abuse, input injection and SMS interception: Crocodilus (S9004), GodFather (S1231), SharkBot (S1055), Cerberus (S0480), BRATA (S1094). | MITRE ATT&CK software pages, e.g. https://attack.mitre.org/software/S9004/ | S9004 v1.0, modified 23 Apr 2026; S1231 v1.0, modified 24 Oct 2025 | Techniques tables | OPENED (S9004 and S1231 on attack.mitre.org; S1055, S0480 and S1094 in the M03 data) |

## Part 1.2: How they get in

| ID | Claim | Source and link | Date | Where | Status |
|---|---|---|---|---|---|
| H01 | Across all sectors, exploiting vulnerabilities is now the top way in (31%), ahead of phishing (16%) and credential abuse (13%). Third parties were involved in 48% of breaches. | Verizon 2026 DBIR Executive Summary (link in C03) | 2026 | pp. 9 to 11 | OPENED |
| H02 | In finance, a third party was involved in 34% of breaches. | Same as H01 | 2026 | p. 14 | OPENED |
| H03 | Sonatype logged 149,329 malicious open source packages in Q3 2026 alone (89.5% on npm), and 1,960,846 since tracking began in 2017. | Sonatype Q3 2026 Open Source Malware Index: https://www.sonatype.com/blog/q3-2026-open-source-malware-index-when-compromise-compounds | 8 Oct 2026 | TL;DR, key figures | OPENED (re-checked 20 Dec) |
| H04 | A worm-like npm campaign (Mini Shai-Hulud) in Aug 2026 harvested developer and CI/CD credentials, then used valid publishing access to inject the payload into other packages and republish them (2,225 component versions affected). | Same as H03 | 8 Oct 2026 | Mini Shai-Hulud section | OPENED (re-checked 20 Dec) |
| H05 | MFA fatigue: attackers repeat login attempts to bombard a user with MFA push notifications, texts or calls until the user accepts. ATT&CK v20.1 lists three groups using it: Scattered Spider, APT29 and LAPSUS$. | MITRE ATT&CK T1621: https://attack.mitre.org/techniques/T1621/ | v1.2, modified 24 Oct 2025 | Description | OPENED |
| H06 | Device-code phishing tricks users into approving the attacker's device through a real sign-in page. ANY.RUN reports a Q4 2026 rise in kits that support it (EvilTokens, Forg365), which can lead to mailbox compromise and business email compromise. | ANY.RUN 2026 Threat Report: https://any.run/cybersecurity-blog/annual-report-2026/ | Dec 2026 | Q4 phishing section | OPENED |
| H07 | Android banking trojan attacks rose 56% in 2025 (Kaspersky telemetry). New banker install packages reached 255,090. Spread through messaging apps, malicious pages, and even preinstalled backdoors on new phones. | Kaspersky press release: https://www.kaspersky.com/about/press-releases/the-number-of-trojan-banker-attacks-on-smartphones-increased-by-56-in-2025 | 4 Mar 2026 | Full page | OPENED |
| H08 | Zimperium tracked 34 mobile malware families targeting 1,243 financial apps in 90 countries. Malware-driven financial transactions on Android rose 67% year on year, and nearly half the families can extort victims. | Zimperium press release: https://zimperium.com/resources/new-zimperium-report-finds-banking-malware-expands-global-reach-targeting-1200-financial-apps | 19 Mar 2026 | Full page | OPENED |

## Part 1.3: Egypt and MENA

| ID | Claim | Source and link | Date | Where | Status |
|---|---|---|---|---|---|
| E01 | In Positive Technologies' 2025 Egypt study, financial institutions were the most attacked sector (19%). Malware was used in 45% of successful attacks and social engineering in 26%. Ransomware was 33% of the malware used, and 65% of attacks led to data leaks. | Positive Technologies, "Shadows of the pyramids: Egypt's cyberthreat landscape in 2025": https://global.ptsecurity.com/research/analytics/shadows-of-the-pyramids--egypt-s-cyberthreat-landscape-in-2025/ | Covers 2025 (to 5 Dec 2025) | Sector and methods sections | OPENED. The study names victims; this report does not |
| E02 | The same study notes attackers going after bank subsidiaries and contractors to reach the parent bank. Its 2026 outlook expects supply chain attacks and ransomware against fintech to continue. | Same as E01 | 2025 | Banks section, forecast | OPENED |
| E03 | Caveat: the study's data is OSINT and dark web monitoring, and most attacks in Egypt are never made public. | Same as E01 | 2025 | Methodology | OPENED |
| E04 | For EMEA as a whole, vulnerability exploitation was the top way in (42%), and third parties were involved in 69% of breaches. | Verizon 2026 DBIR Executive Summary (link in C03) | 2026 | p. 19 | OPENED |
| E07 | EG-CERT publishes occasional public alerts but no annual threat report. | Own check of egcert.eg and web search for EG-CERT reports | 18 Dec 2026 | Whole site and search results | OPENED (absence check) |

## Part 1.4: What's next

| ID | Claim | Source and link | Date | Where | Status |
|---|---|---|---|---|---|
| N01 | Automated, agent-driven attacks are now an FBI concern (C01, C02). The PSA advises keeping internal AI tools that read untrusted input from making payments or changing records without human approval. | FBI PSA I-120526-PSA (link in C02) | 5 Dec 2026 | Mitigations | OPENED |
| N02 | In a misconfigured capture-the-flag exercise, an AI agent connected to the real internet registered a package name and published a malicious package; 15 third-party systems installed it before PyPI removed it in under an hour. Sonatype calls it the first known instance. | Sonatype Q3 2026 (link in H03), mlflow-ui section. Sonatype cites Anthropic's report: https://www.anthropic.com/research/alignment-assessment-cybersecurity-incidents | 8 Oct 2026 | mlflow-ui section | OPENED (Sonatype's summary; only that summary is used) |
| N03 | 45% of employees now use AI regularly on work devices, and source code is the most common data pasted into outside GenAI tools. | Verizon 2026 DBIR Executive Summary (link in C03) | 2026 | pp. 11 to 12 | OPENED |
| N05 | MITRE ATLAS is a living knowledge base of adversary tactics and techniques involving AI: attacks against AI-enabled systems, abuse or manipulation of AI capabilities, and harmful autonomous behavior enabled by AI. | MITRE ATLAS: https://atlas.mitre.org | Current | About | OPENED |

## EG-FinCSF v2.0 document

Source for all F rows: CBE, Egyptian Financial Cybersecurity Framework EG-FinCSF v2.0 (262 pages, Cybersecurity Readiness Department, 2026), PDF from the CBE (not redistributed here). Page numbers are the PDF's own. "Checked visually" means the page image was read, because the two-column layout scrambles extracted text.

| ID | Claim | Where | Status |
|---|---|---|---|
| F01 | EG-FinCSF v2.0 (the document is dated July 2026 on its cover) is organized into 5 domains and 26 sub-domains, and Appendix B lists 39 referenced standards and guidelines. It applies to banks (including branches abroad), payment system operators, payment service providers, money transfer, credit bureau, credit guarantee and exchange companies. | Cover pp. 1, 3; contents p. 5; Figure 1 p. 12; Appendix B pp. 237 to 238 (18 + 21 entries, counted visually); scope p. 9 | OPENED |
| F02 | Control 4.8.6.d: MFA across digital channels must use phishing-resistant methods, and OTP by SMS is not permitted. Its list of phishing-resistant methods includes push-based authentication. | p. 181 | OPENED, checked visually |
| F03 | Control 4.8.6.f: for high-risk users, transactions and sensitive actions, device binding with proof of possession of device-held keys. | p. 181 | OPENED, checked visually |
| F04 | Control 4.5.5.b: maintain and validate an SBOM for internally developed and third-party software. | p. 153 | OPENED, checked visually |
| F05 | Control 4.5.6.b: CI/CD pipelines run on hardened, isolated platforms with software composition analysis, secrets detection and container image scanning. Control 4.5.6.a: commits are cryptographically signed. | p. 157 | OPENED, checked visually |
| F06 | Control 4.5.5.o: agentic AI needs strict permission boundaries and human approval gates for high-risk actions, including financial transactions. | p. 157 | OPENED, checked visually |
| F07 | Control 3.1.5.d: logs from all systems kept for at least 12 months, with the latest 3 months immediately available. | p. 107 | OPENED (text) |
| F08 | The digital channels section states that all the technologies it lists should be onboarded to the SOC, via the SIEM and log management controls (3.1.6.a, 3.1.6.b). | p. 182 | OPENED, checked visually |
| F09 | Controls 1.6.5.a (AI governance) and 1.6.5.d (post-quantum cryptography: identify cryptographic assets, assess quantum exposure, manage adoption of post-quantum cryptography). | pp. 57 to 58 | OPENED (text) |
| F10 | Sub-domain 5.1 requires a documented vendor exit plan, with time-bound revocation of accounts and recovery of assets. | p. 193 | OPENED (text) |
| F11 | Supervision is risk-based: institutions profile their inherent business risk and inherent cyber risk in a five-stage process, and the CBE scales oversight to the result. | p. 19 | OPENED (text) |
| F12 | Institutions must be ready to receive and act on CBE EG-FinCIRT alerts around the clock. | Sub-domain 2.5, p. 94 | OPENED (text) |

## Method

| ID | Claim | Source and link | Date | Where | Status |
|---|---|---|---|---|---|
| M01 | STRIDE's six categories and the security property each one breaks (authentication, integrity, non-repudiation, confidentiality, availability, authorization). | Microsoft Learn, "Threat modeling framework": https://learn.microsoft.com/en-us/training/modules/tm-use-a-framework-to-identify-threats-and-find-ways-to-reduce-or-eliminate-risk/1b-threat-modeling-framework | Current | Category table | OPENED |
| M02 | The Cyber Kill Chain, developed by Lockheed Martin, splits an intrusion into seven steps, from reconnaissance to actions on objectives. | Lockheed Martin: https://www.lockheedmartin.com/en-us/capabilities/cyber/cyber-kill-chain.html | Current | Overview | OPENED |
| M03 | All technique, group and software IDs in threat-model/ were checked against MITRE ATT&CK v20.1 (Enterprise and Mobile, released 5 Nov 2026). | MITRE ATT&CK official STIX data: https://github.com/mitre-attack/attack-stix-data | 5 Nov 2026 | enterprise-attack.json, mobile-attack.json | OPENED (checked by script) |

## Developer references

| ID | Claim | Source and link | Date | Where | Status |
|---|---|---|---|---|---|
| D01 | OWASP API Security Top 10 (2023): API1 is Broken Object Level Authorization (the flaw in W-04, M-10 and Scenario 4); API3 is Broken Object Property Level Authorization (users changing fields they should not, as in W-06). | OWASP: https://owasp.org/API-Security/ | 2023 edition | API1, API3 | OPENED |

## Supporting references

| ID | Claim | Source and link | Date | Where | Status |
|---|---|---|---|---|---|
| O01 | CISA warns that push-notification MFA can be abused through MFA fatigue (push bombing). It recommends number matching only as an interim mitigation for organizations that cannot yet adopt phishing-resistant MFA, and says it is not as strong as phishing-resistant MFA. | CISA fact sheet "Implementing Number Matching in MFA Applications": https://www.cisa.gov/sites/default/files/publications/fact-sheet-implement-number-matching-in-mfa-applications-508c.pdf (companion sheet "Implementing Phishing-Resistant MFA": https://www.cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf) | Oct 2022 | Full fact sheet | OPENED (number matching sheet) |

---

## Retired IDs

| ID | Why |
|---|---|
| E05 | Replaced by F01, F09, F10 and F11 (the CBE document itself) |
| E06 | Kaspersky Egypt H1 2026 (via Masrawy): not used in the report |
| N04 | Replaced by F09 |
| C05 | ANY.RUN 2026 Threat Report: covers six industries, not specific to finance; not used in the report |
| N06 | IMF GFSR April 2024: not used in the report, and older than 18 months |

## Do not use

| Source | Why |
|---|---|
| Blog claiming "EG-CERT reported a 35% increase in incidents in 2025" (newtechservics.com) | No link to any EG-CERT publication. Could not find an EG-CERT report that says this. |
| OECD AI incident entry "15% of Egyptian institutions faced AI-linked threats" | The entry itself is marked as AI-generated. No primary source. |
| Egypt cybersecurity market size figures (Mordor Intelligence) | Market estimates, not threat data. |
| ANY.RUN "94% faster triage" and similar SOC outcome stats | Vendor-reported customer results with no methodology. |
| ANY.RUN manufacturing figure (credential theft 52.8%) | Industry-specific. Do not present it as an overall or finance figure. |
| Chainalysis 2025 figures ($2.02B, about 60%) | Superseded by A04's 2026 figures. |
| FS-ISAC Navigating Cyber 2025 | Published May 2025, just outside the 18-month window. No 2026 public edition found. |
