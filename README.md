# Threats Against Financial Organizations: Egypt and Worldwide (2026)

### With a reference threat model

**Author:** Marco M. Morcos | **Version:** 1.0 | **Published:** 23 December 2026 | **License:** [CC BY 4.0](LICENSE)

Built only from public sources. Every claim is cited in [sources.md](sources.md). No victim organizations are named.

## Contents

- [Introduction](#introduction)
- [Part 1: The landscape](#part-1-the-landscape)
  - [1.1 Who attacks](#11-who-attacks)
  - [1.2 How they get in](#12-how-they-get-in)
  - [1.3 Egypt and MENA](#13-egypt-and-mena)
  - [1.4 What's next](#14-whats-next)
- [Part 2: Four reference threat models](#part-2-four-reference-threat-models)
  - [2.1 The reference wallet](#21-the-reference-wallet)
  - [2.2 Mobile banking](#22-mobile-banking)
  - [2.3 Core banking](#23-core-banking)
  - [2.4 Internal processes](#24-internal-processes)
  - [2.5 What the four models share](#25-what-the-four-models-share)
- [Part 3: What to do](#part-3-what-to-do)
  - [3.1 Controls by SDLC phase](#31-controls-by-sdlc-phase)
  - [3.2 Process controls](#32-process-controls)
  - [3.3 Where Egypt's framework already points](#33-where-egypts-framework-already-points)
- [Closing](#closing)
- [Appendices](#appendices)

---

## Introduction

In 2026, part of the work of breaking into an organization can be handed to software. In November, the FBI warned that criminals had repurposed ARTEX, an open-source AI penetration testing framework, to automate intrusions, with some reaching privileged access in under three hours [C01]. The warning listed financial services first among the targeted sectors [C01b]. A month later, it called ARTEX one example of a wider shift toward largely automated attacks [C02].

The ways in have not changed much: attackers still come through people and code [C03]. What has changed is the speed. That makes an old gap more expensive. Developers see the code, SOC analysts see the logs, and attackers move through the space between them. This report argues that SOC and dev teams catch attacks faster when they share signals. In Egypt, the timing matters too: in December 2026 the Central Bank launched the second edition of its financial cybersecurity framework [C04, F01].

The report has three parts. Part 1 covers who attacks financial organizations, how they get in, what is different in Egypt and the wider MENA region, and what comes next. Part 2 applies that to four fictional systems (a mobile wallet, a bank's mobile banking channel, a core banking environment, and the bank's internal processes) and outlines six attacks, each walked through step by step in the repo. Part 3 lists controls for each stage of the software lifecycle, along with the log and the alert that would catch each attack. It is written for SOC analysts, developers, and anyone curious about how attacks on financial systems work. An appendix explains every ID code and technical term.

---

## Part 1: The landscape

### 1.1 Who attacks

Most breaches at financial organizations are caused by outsiders who want money, not by spies. In Verizon's 2026 Data Breach Investigations Report (DBIR), which covers incidents from late 2024 to late 2025, 88% of finance breaches came from outside the organization and 98% were financially motivated. Espionage was only 3% [A01]. That helps defenders: attackers after a payout head for the same places every time, which are payment flows, credentials, and data they can sell or use for extortion.

Some of the most capable thieves work for a government. APT38, a North Korean state-sponsored group, has targeted banks, crypto exchanges, SWIFT systems (the network banks use for international payment messages) and ATMs in at least 38 countries since at least 2014 [A02]. It gets in through spearphishing (emails written for one specific person), compromised websites and malicious npm packages, and it has altered SWIFT messages to hide fraudulent transfers [A03]. According to Chainalysis' preliminary figures, suspected North Korea-linked actors stole nearly $8 billion in crypto from January to early December 2026, about 86% of the value stolen in that period [A04]. For developers, the npm detail matters most: one of the most capable financial thieves treats the package registry as a way in.

Other groups specialize. Evilnum, active since at least 2018, targets fintech companies that run online trading platforms. Its phishing goes to support staff and account managers, and the lures look like the customer ID documents those staff handle every day [A05]. So phishing aimed at ordinary fintech staff deserves as much attention as phishing aimed at executives. Espionage groups are active in the region too. MuddyWater, part of Iran's intelligence ministry, has targeted finance among other sectors in the Middle East, and in 2025 it was reported targeting technology and industrial organizations in Egypt and Israel [A06]. Its reported targets in Egypt were not banks, so read this as a regional signal rather than a direct threat to Egyptian finance.

### 1.2 How they get in

Attackers use four main doors. None of them is new, and that is the point.

**Door 1: exposed software.** Exploiting vulnerabilities in internet-facing systems is now the top way in across all sectors (31% of breaches), ahead of phishing (16%) and credential abuse (13%) [H01]. Finance follows the same pattern: 22%, narrowly ahead of phishing at 20% [C03]. Unpatched libraries and forgotten endpoints are the developer's side of this door. Web application firewall (WAF) and vulnerability scan logs are the SOC's side.

**Door 2: people.** Phishing (20%) and credential abuse (15%) follow close behind in finance, and 65% of finance breaches involved a human element [C03]. Multi-factor authentication (MFA) does not stop all of it. An attacker with a stolen password can spam login prompts until the user taps "approve" (MFA fatigue) [H05], or trick the user into approving the attacker's device on a real sign-in page (device-code phishing) [H06]. ATT&CK documents several groups using MFA prompt spam, including Scattered Spider, which pairs it with voice phishing [H05, A07]. Both tricks look like normal logins, so they show up only in identity provider logs: a burst of prompts for one user, or a new device right after an odd approval.

**Door 3: code and the supply chain.** Attackers poison the open source packages developers install. Sonatype counted 149,329 malicious packages in the third quarter of 2026 alone, almost 90% of them on npm [H03]. In August 2026, a worm-like npm campaign stole developer and CI/CD credentials and used them to publish infected versions of other packages [H04]. Because this code runs on laptops and build servers, build and registry logs need the same monitoring as production.

**Door 4: the customer's phone.** Android banking trojans (malware disguised as real apps) do more than steal passwords: documented families draw fake screens over banking apps and tap and type inside them [A08]. According to Kaspersky data, attacks by these trojans rose 56% in 2025 [H07], and Zimperium found malware-driven financial transactions on Android up 67% in a year [H08]. When fraud runs on the customer's own device, the login looks legitimate, so detection moves to transaction patterns and device signals.

Third parties sit behind all four doors: a partner or supplier was involved in 34% of finance breaches [H02]. And the AI tools from the introduction added no fifth door. The FBI's ARTEX warning lists known weaknesses: unsigned SAML assertions (login tokens passed between systems), passwords left in JavaScript code, stolen vendor credentials, and APIs with no authentication [C01c]. Automation made the old doors faster to find.

### 1.3 Egypt and MENA

Finance is a prime target in Egypt. In Positive Technologies' study of 2025 attacks on Egypt, financial institutions were the most attacked sector (19%) [E01]. Malware was used in 45% of successful attacks and social engineering in 26%, and 65% of attacks ended in data leaks [E01]. Attackers also went after bank subsidiaries and contractors to reach the parent bank, and the study expects supply chain attacks and ransomware against fintech to continue in 2026 [E02]. Across Europe, the Middle East and Africa (EMEA), exposed software and suppliers matter even more: vulnerability exploitation was the top way in (42%), and third parties were involved in 69% of breaches [E04].

The regulator is responding. On 6 December 2026, the Central Bank of Egypt (CBE) launched EG-FinCSF v2.0 [C04], a financial cybersecurity framework (the document itself is dated July 2026) with 5 domains and 26 sub-domains, drawing on 39 referenced standards and guidelines [F01]. Supervision is risk-based: each institution profiles its business and cyber risk, and the CBE scales oversight to match [F11]. The framework applies to payment service providers and money transfer companies as well as banks [F01], requires exit plans for vendors [F10], and has dedicated controls for AI governance and post-quantum cryptography [F09]. For an Egyptian fintech, vendor access and build pipelines are now a regulatory question, not only a security one.

One caveat: public incident data for Egypt is thin. The figures above come from public reports and dark web monitoring, and most attacks are never disclosed [E03]. EG-CERT publishes occasional public alerts but no annual threat report (checked December 2026) [E07]. For the financial sector, the CBE runs its own team, EG-FinCIRT, and supervised institutions must be ready to act on its alerts around the clock [F12].

### 1.4 What's next

**Automated attacks are here.** The FBI describes a shift toward attacks that are largely automated, from reconnaissance to data theft [C01, C02]. Defense has to match that speed, which is the strongest case for SOC and dev teams sharing signals. The FBI also advises that internal AI tools reading untrusted input should not be able to make payments or change records without human approval [N01].

**AI is entering the development pipeline.** Sonatype reports the first known case of an AI agent, during a misconfigured test, publishing a malicious package that real systems then installed [N02]. And source code is the data employees most often paste into outside AI tools [N03].

**Quantum is a planning problem now.** EG-FinCSF v2.0 asks institutions to inventory their cryptography and plan a move to quantum-resistant encryption [F09].

> **AI threats have their own map.** MITRE ATLAS is a knowledge base of adversary behavior involving AI. It covers attacks against AI-enabled systems, such as poisoning a model or manipulating an AI agent through its inputs, and also the abuse of AI capabilities and harmful autonomous behavior [N05]. That second part is where autonomous attack tools like ARTEX fit. This report maps the intrusion techniques themselves to MITRE ATT&CK. An ATLAS mapping is planned for v1.1.

> **Emerging threats** are tracked with confidence labels in [emerging.md](emerging.md), which is updated after release.

---

## Part 2: Four reference threat models

Part 1 described who attacks and how they get in. Part 2 applies that to four fictional systems, built from common public patterns: a mobile wallet, a bank's mobile banking channel, a core banking environment, and the bank's internal business processes.

Each model follows the same method ([method.md](threat-model/method.md)). The system is drawn as a data-flow diagram. Six STRIDE threats are found at each of four trust boundaries, the places where data passes between parties that trust each other differently. The threats are linked to the actors from Part 1 using MITRE ATT&CK v20.1, and the most important attacks are walked through the Cyber Kill Chain. In total: 96 threats, 53 rated High, and six scenarios.

### 2.1 The reference wallet

A mobile wallet with sign-up and ID checks, instant transfers, bill payments and virtual cards. Its apps run in a public cloud, and its ledger runs in its own data center.

```mermaid
flowchart LR
  classDef ext fill:#f2f2f2,stroke:#555,color:#111
  classDef proc fill:#e8f0fe,stroke:#1a56db,color:#111
  classDef store fill:#fff4e5,stroke:#b45309,color:#111

  CUST["Customer + wallet app"]:::ext

  subgraph TB1["TB1: Internet to cloud edge"]
    GW(["API gateway + WAF"]):::proc
  end

  subgraph CLOUD["Cloud app zone"]
    direction TB
    IDS(["Identity service"]):::proc
    ONB(["Onboarding service"]):::proc
    SVC(["Payments, cards, bills services"]):::proc
    FRD(["Fraud engine"]):::proc
    NTF(["Notification service"]):::proc
    BO(["Back-office portal"]):::proc
    CDB[("Customer database")]:::store
  end

  subgraph TB2["TB2: Third-party providers"]
    direction TB
    KYC["KYC vendor"]:::ext
    CPR["Card processor + billing aggregator"]:::ext
    SMS["SMS / push provider"]:::ext
  end

  subgraph TB3["TB3: Own data center"]
    direction TB
    LED[("Core ledger")]:::store
    CON(["Payment network connector + HSM"]):::proc
  end

  IPN["National instant payment network"]:::ext

  subgraph TB4["TB4: Build and admin plane"]
    direction TB
    STAFF["Support / ops staff"]:::ext
    WIDP(["Workforce IdP + MFA"]):::proc
    DEV["Developers"]:::ext
    CI(["Repo + CI/CD + registry"]):::proc
  end

  CUST -->|"F1"| GW
  GW -->|"F2"| IDS
  GW -->|"F3"| SVC
  GW -->|"F3"| ONB
  ONB <-->|"F4"| KYC
  SVC <-->|"F5, F6"| CPR
  NTF -->|"F7"| SMS
  SVC -->|"F8"| LED
  LED --- CON
  CON <-->|"F9"| IPN
  SVC -->|"F10"| FRD
  IDS --> NTF
  IDS --- CDB
  ONB --- CDB
  STAFF -->|"F11"| WIDP
  WIDP --> BO
  BO -->|"F11"| IDS
  DEV -->|"F12"| CI
  CI -->|"F12 deploy"| SVC
```

**What stands out:** the build and admin plane (TB4). Five of its six threats rate High, because a stolen support-agent account or a poisoned build bypasses every customer-facing control (W-19 to W-24). At the customer edge, the most likely threat is an API that checks that a user is logged in but not that the record is theirs (W-04), one of the known weaknesses the FBI saw automated attacks exploit [C01c].

**Scenarios:** (1) a support agent's account taken over through phishing and MFA fatigue, used to reset customers' devices and drain their balances; (2) a malicious open source package that steals the pipeline's secrets and pushes a backdoored image.

Full model: [threat-model/wallet/](threat-model/wallet/)

### 2.2 Mobile banking

A bank's mobile app, its backend, and the path into core banking.

```mermaid
flowchart LR
  classDef ext fill:#f2f2f2,stroke:#555,color:#111
  classDef proc fill:#e8f0fe,stroke:#1a56db,color:#111
  classDef store fill:#fff4e5,stroke:#b45309,color:#111

  subgraph TB1["TB1: Customer's phone (OS and other apps)"]
    direction TB
    CUST["Customer"]:::ext
    OTH["Other apps, incl. possible malware"]:::ext
    APP(["Mobile banking app + embedded SDKs"]):::proc
    KS[("On-device keystore")]:::store
  end

  STORE["App stores"]:::ext

  subgraph TB2["TB2: Internet to bank edge"]
    direction TB
    GW(["API gateway + WAF + bot defense"]):::proc
  end

  subgraph BANK["Bank mobile backend"]
    direction TB
    AUTH(["Auth server + device registration"]):::proc
    BFF(["Mobile backend API"]):::proc
    RISK(["Fraud + device-risk engine"]):::proc
    NTF(["Notification service"]):::proc
  end

  subgraph TB3["TB3: Third parties"]
    direction TB
    SDKV["SDK vendors: analytics, device risk"]:::ext
    SMS["SMS / push provider"]:::ext
  end

  subgraph TB4["TB4: Core banking integration"]
    direction TB
    INT(["Integration layer"]):::proc
    CORE[("Core banking system")]:::store
  end

  STORE -->|"F1 install"| APP
  CUST --> APP
  OTH -.->|"F2 overlays, accessibility"| APP
  APP --- KS
  APP -->|"F3 login, payments"| GW
  GW -->|"F4"| AUTH
  GW -->|"F4"| BFF
  BFF -->|"F5 scoring"| RISK
  APP -->|"F6 telemetry"| SDKV
  NTF -->|"F7 OTP, alerts"| SMS
  SMS -->|"F7"| CUST
  BFF -->|"F8 transfers, balances"| INT
  INT --- CORE
```

**What stands out:** the customer's own phone (TB1). The bank does not control the device, and banking malware already on it can draw fake screens, read OTPs and tap inside the real app (M-01 to M-06). ATT&CK for Mobile documents these abilities for families such as Crocodilus, GodFather and SharkBot [A08].

**Scenarios:** (3) an Android banking trojan makes a transfer inside the customer's own session; (4) an autonomous attack framework maps the banking API and collects data from an endpoint that does not check ownership, in hours [C01].

Full model: [threat-model/mobile-banking/](threat-model/mobile-banking/)

### 2.3 Core banking

The systems that hold balances and connect the bank to domestic and international payment networks.

```mermaid
flowchart LR
  classDef ext fill:#f2f2f2,stroke:#555,color:#111
  classDef proc fill:#e8f0fe,stroke:#1a56db,color:#111
  classDef store fill:#fff4e5,stroke:#b45309,color:#111

  subgraph TB1["TB1: Channels"]
    direction TB
    DIG(["Mobile + internet banking backends"]):::proc
    BR(["Branch / teller systems"]):::proc
    ATM(["Card and ATM switch"]):::proc
  end

  subgraph CORE["Core zone"]
    direction TB
    INT(["Integration layer"]):::proc
    CBS(["Core banking system"]):::proc
    DB[("Core database: accounts, ledger")]:::store
    PH(["Payment hub"]):::proc
    HSM(["HSM"]):::proc
  end

  subgraph TB2["TB2: Payment operations zone"]
    direction TB
    OPS["Payment operators"]:::ext
    JMP(["Jump hosts + privileged access"]):::proc
    MSG(["Payment messaging gateway"]):::proc
  end

  subgraph CORP["Corporate IT network"]
    direction TB
    STAFF["Staff: email, web, office apps"]:::ext
  end

  subgraph TB3["TB3: External payment networks"]
    direction TB
    INTL["International payment messaging network"]:::ext
    RTGS["Central bank settlement and clearing"]:::ext
  end

  subgraph TB4["TB4: Batch, files and reconciliation"]
    direction TB
    MFT(["Managed file transfer"]):::proc
    REC(["Reconciliation system"]):::proc
    DWH[("Data warehouse")]:::store
  end

  DIG -->|"F1"| INT
  BR -->|"F1"| INT
  ATM -->|"F1"| INT
  INT --> CBS
  CBS --- DB
  CBS -->|"F2"| PH
  PH --- HSM
  STAFF -->|"F3 operator login"| JMP
  OPS --> JMP
  JMP -->|"F4"| MSG
  PH -->|"F5 payment messages"| MSG
  MSG <-->|"F6"| INTL
  PH <-->|"F7"| RTGS
  CBS -->|"F8 end-of-day files"| MFT
  MFT --> REC
  MFT --> DWH
  INTL -.->|"F9 statements"| REC
```

**What stands out:** the line between the corporate network and payment operations (TB2), where all six threats rate High. ATT&CK documents APT38 phishing its way in, recording keystrokes, and altering payment messages and records [A03]. This model adds the step in between: using captured operator credentials to cross from the corporate network into payment operations.

**Scenario:** (5) stolen operator access used to send fraudulent payment messages, then hide them from reconciliation.

Full model: [threat-model/core-banking/](threat-model/core-banking/)

### 2.4 Internal processes

Vendor bank-detail changes, payment approvals, help-desk resets, and access changes: the human steps around the systems.

```mermaid
flowchart LR
  classDef ext fill:#f2f2f2,stroke:#555,color:#111
  classDef proc fill:#e8f0fe,stroke:#1a56db,color:#111
  classDef store fill:#fff4e5,stroke:#b45309,color:#111

  subgraph TB1["TB1: Outside parties to staff"]
    direction TB
    VEN["Vendors and partners"]:::ext
    IMP["Impersonators"]:::ext
    CH(["Email, phone, chat"]):::proc
  end

  subgraph STAFFZ["Staff"]
    direction TB
    MAK["Maker: requests a change or payment"]:::ext
    CHK["Checker: approves"]:::ext
    ADM["IT admins"]:::ext
  end

  subgraph TB2["TB2: Identity and help desk"]
    direction TB
    HD(["Help desk: password and MFA resets"]):::proc
    IAM(["Identity + privileged access"]):::proc
  end

  subgraph TB3["TB3: Maker-checker workflow"]
    direction TB
    WF(["Approval workflow"]):::proc
    VM[("Vendor master data")]:::store
    CHG(["Change and access requests"]):::proc
  end

  subgraph TB4["TB4: Payment execution"]
    direction TB
    PAY(["Payment run / bank payment system"]):::proc
  end

  LOG[("Audit logs + SIEM")]:::store

  VEN -->|"F1 requests"| CH
  IMP -.->|"F1 lookalike requests"| CH
  CH --> MAK
  MAK -->|"F2 reset request"| HD
  HD --> IAM
  ADM -->|"F3 privileged access"| IAM
  MAK -->|"F4 submit"| WF
  CHK -->|"F4 approve"| WF
  WF -->|"F5 update"| VM
  WF --> CHG
  VM -->|"F6 payee details"| PAY
  WF -->|"F6 approved payments"| PAY
  IAM -.->|"F7"| LOG
  WF -.->|"F7"| LOG
```

**What stands out:** most High threats here involve no malware at all. A legitimate person uses a legitimate system to do the wrong thing, because the process did not force a check: one person acting as both maker and checker, a checker approving without seeing what changed, or a help desk resetting MFA for a convincing caller (I-07, I-13, I-18).

**Scenario:** (6) a fraudster poses as a vendor, gets the vendor's bank details changed, and collects the next legitimate payment.

Full model: [threat-model/internal-processes/](threat-model/internal-processes/)

### 2.5 What the four models share

In every model, the highest-risk boundary is where a trusted identity can be borrowed: a support agent's account, a customer's own phone, a payment operator's login, or a vendor's name. Attackers do not need to break the strongest controls if they can act as someone those controls already trust. That is why the detections in Part 3 lean on identity signals and on the build pipeline, and why they work best when SOC and development teams share them.

---

## Part 3: What to do

Each scenario in the model folders ends with "where to break the chain". This part turns those points into controls, grouped by the phase of the software lifecycle where they are built. Every control comes with a **SOC view**: the log where the attack shows up and the detection that catches it. A control without a detection fails silently, and a detection without the right log never fires.

For institutions in Egypt, the last column links each control to the CBE's EG-FinCSF v2.0 [F01]. These links are this report's own mapping; read the control itself before relying on it. Full lists, with detection logic written out step by step, are in each model's `controls.md`.

### 3.1 Controls by SDLC phase

| Phase | Control | Breaks | Log source | Detection (SOC view) | EG-FinCSF v2.0 |
|---|---|---|---|---|---|
| Design | Phishing-resistant MFA for staff; number matching where push remains | Scenarios 1, 5 | Identity provider sign-in and MFA logs | A burst of MFA prompts for one user, then an approval from a new device | 4.1.6.e |
| Design | Two-person approval for anything that moves money or changes who controls an account (device resets, payee changes, payment release) | Scenarios 1, 5, 6 | Back-office and workflow audit logs | Same user as maker and checker; one agent doing many resets; approvals seconds after creation | 4.1.5.d, 4.1.6.c |
| Design | Customer authentication without SMS OTP: in-app approval bound to a key held on the device | Scenarios 1, 3 | Auth server, device binding events | New device binding, then a new payee and a large transfer in one session | 4.8.6.d, 4.8.6.f |
| Code | Check object ownership on every API request, server side, and which fields each user may change (OWASP API1 and API3 [D01]); keep an inventory of every endpoint | Scenario 4 | API gateway and application logs | One session reading many customers' records; calls to endpoints outside the inventory | 4.5.5.j, 4.8.6.j |
| Code | Runtime protection in the app: detect repackaging and hooking, block overlays, report active accessibility or screen sharing | Scenario 3 | App telemetry to the fraud engine | Accessibility or screen sharing active while a transfer is confirmed | 4.8.6.n, 4.8.6.g |
| Build | Exact dependency versions, updated only by reviewed pull requests; dependency and secrets scanning in CI; an SBOM per release | Scenario 2 | CI logs, scan results, repository audit log | A dependency changes version with no pull request behind it | 4.5.5.b, 4.5.6.b |
| Build | Short-lived CI credentials; runners can reach only the registries they need | Scenario 2 | Cloud audit log, runner outbound-connection logs | Pipeline credentials used from outside the CI network | 4.5.6.b, 5.2.5.e |
| Deploy | Sign build artifacts; production runs only signed images from the pipeline (this stops images pushed from outside the pipeline, not a poisoned dependency the pipeline itself builds) | Scenario 2, phase 7 | Registry audit and cluster deployment-approval logs | Image pushed by an identity that is not the pipeline | 4.8.6.a |
| Deploy | AI agents that can act need a human to approve payments, deletions and privilege changes | Part 1.4 | Agent action logs | An agent starting a financial action with no approval record | 4.5.5.o |
| Run | Central logging from identity, API, CI/CD, back-office and payment systems; 12 months kept, 3 months searchable | All | SIEM | Feeds every detection in this table | 3.1.5.c, 3.1.5.d |
| Run | Fraud, SOC and call center share alerts and cases | Scenarios 1, 3, 4 | Fraud engine, SIEM | Fraud alert on a customer whose device an agent reset in the last 24 hours | 4.8.6.b, 4.8.5.c |
| Run | Payment zone separated from corporate IT; operators use dedicated machines through jump hosts | Scenario 5 | Network and privileged access logs | Operator login from an unexpected workstation, time or network | 4.7, 4.1.5.h |

### 3.2 Process controls

Scenario 6 needs no malware, so its controls are about how people work, grouped by process stage instead of lifecycle phase. The last row comes from Scenario 5 (core banking), because the same check catches payment fraud from either route.

| Stage | Control | Log source | Detection (SOC view) | EG-FinCSF v2.0 |
|---|---|---|---|---|
| Request | Monitor lookalike domains of the bank and key vendors; enforce SPF, DKIM and DMARC | Email gateway | Mail from a new domain that looks like a known vendor | 4.4.6.a, 4.4.6.b |
| Approve | Confirm every bank-detail change by calling a number already on file; record the call | Workflow audit log | Change approved with no callback recorded | (no direct control found) |
| Execute | Hold the first payment to changed bank details | Payment run | Payment to details changed in the last 7 days | (no direct control found) |
| Reconcile (Scenario 5) | Reconcile against statements that go straight to a team outside payment operations | Reconciliation system | A payment the network saw with no matching internal record | (no direct control found) |

### 3.3 Where Egypt's framework already points

Several of these controls are already requirements for institutions supervised by the CBE. EG-FinCSF v2.0 does not permit SMS OTP in digital channels and calls for phishing-resistant MFA [F02]. One point deserves care: the framework lists push-based authentication among its phishing-resistant methods [F02], while CISA warns that push MFA can be defeated by MFA fatigue and treats number matching only as an interim step, weaker than phishing-resistant MFA [O01]. Plain push prompts are what Scenario 1 abuses, so institutions should not assume they meet the bar. The framework also asks for an SBOM and for dependency and secrets scanning in CI/CD pipelines [F04, F05]. It requires human approval before an AI agent carries out financial transactions [F06], and it requires logs from all systems to be kept for at least 12 months [F07]. It also states that the security technology it lists for digital channels should be connected to the SOC [F08]. That is the argument of this report, in the regulator's own framework: controls only count when someone is watching what they see.

---

## Closing

None of the ways in described here is new. Phishing, unpatched software, stolen credentials and poisoned packages have been around for years, and the first three are still the top ways into financial organizations [C03, H01]. What changed in 2026 is the speed: some automated intrusions reached privileged access in under three hours [C01]. Against that speed, the most useful defenses in this report are not new products but connections: an identity alert that reaches the fraud team, a build log the SOC can read, a payment change that a second person has to approve. Part 2 found the same weak point in all four models: a trusted identity that someone else can borrow. In Egypt, the CBE's new framework already asks for these connections [F02, F08].

This is version 1.0. The threat models, sources and the emerging-threats watchlist are on GitHub, and corrections are welcome. A mapping to MITRE ATLAS is planned for v1.1.

---

## Appendices

- [Glossary: ID codes and terms](glossary.md)
- [Sources and claim log](sources.md)
- [Emerging threats watchlist](emerging.md) (updated after release)
- [Threat model method](threat-model/method.md)