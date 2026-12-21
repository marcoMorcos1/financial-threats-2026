# Appendix: how to read the IDs, and terms used

## 1. ID codes

### Sources (no hyphen, defined in sources.md)

| Code | Means | Example |
|---|---|---|
| C | Claims used in the introduction | C01: the FBI's ARTEX warning |
| A | **A**ctors: who attacks (Part 1.1) | A02: APT38 |
| H | **H**ow they get in (Part 1.2) | H03: malicious open source packages |
| E | **E**gypt and MENA (Part 1.3) | E01: Positive Technologies Egypt study |
| N | What's **n**ext (Part 1.4) | N05: MITRE ATLAS |
| F | The CBE's EG-**F**inCSF v2.0 document | F02: no SMS OTP in digital channels |
| M | **M**ethod references | M01: STRIDE |
| D | **D**eveloper references | D01: OWASP API Security Top 10 |
| O | Other supporting references | O01: CISA guidance on MFA fatigue |

### Threat models (with a hyphen, defined in threat-model/)

| Code | Means | Example |
|---|---|---|
| W-01 to W-24 | **W**allet threats | W-19: support-agent account takeover |
| M-01 to M-24 | **M**obile banking threats | M-02: malware tapping inside the banking app |
| C-01 to C-24 | **C**ore banking threats | C-07: stolen operator credentials |
| I-01 to I-24 | **I**nternal process threats | I-01: fake vendor bank-detail change |
| W-C1, M-C1, C-C1, I-C1 | **C**ontrols for each model | W-C1: phishing-resistant MFA for staff |
| TB1 to TB4 | **T**rust **b**oundaries in each model | TB4 (wallet): build and admin plane |
| F1, F2... | Data **f**lows in each model's diagram | F11 (wallet): staff support actions |
| Scenario 1 to 6 | Attacks walked through the kill chain | Scenario 6: vendor bank-detail fraud |

**Watch the hyphen.** C01 (no hyphen) is a source. C-01 (with a hyphen) is a core banking threat. M01 is a method reference; M-01 is a mobile banking threat. Same with F01 (a CBE source) and F1 (a data flow).

### Ratings and tiers

| Code | Means |
|---|---|
| L / M / H | Low, Medium, High: used for likelihood and impact in the STRIDE tables |
| High / Medium / Low | Overall threat rating, from the matrix in method.md |
| T1 to T4 | Source tiers in sources.md: T1 official, T2 research, T3 news, T4 social posts |

### MITRE ATT&CK codes

| Code | Means | Example |
|---|---|---|
| T1234 | An ATT&CK technique | T1621: MFA request generation |
| T1234.001 | A sub-technique (a more specific version) | T1566.002: phishing with a link |
| G1234 | A threat group | G0082: APT38 |
| S1234 | A piece of software or malware | S9004: Crocodilus |

### EG-FinCSF control numbers

Example **4.8.6.d**: domain 4, sub-domain 8 (digital channels), section 6 (technology controls; section 5 holds process controls), control d.

### STRIDE letters

**S**poofing, **T**ampering, **R**epudiation, **I**nformation disclosure, **D**enial of service, **E**levation of privilege. See method.md.

## 2. Terms

| Term | Plain meaning |
|---|---|
| API | The interface an app uses to talk to a server |
| ATT&CK | MITRE's public catalog of how attackers operate, technique by technique |
| ATLAS | MITRE's catalog of adversary behavior involving AI |
| BEC (business email compromise) | Fraud where an attacker poses as a trusted person or company by email to redirect money |
| BOLA (broken object-level authorization) | An API checks that you are logged in, but not that the record you asked for is yours |
| CI/CD | The automated pipeline that builds, tests and deploys code |
| Data-flow diagram | A drawing of a system's parts and how data moves between them |
| Device-code phishing | Tricking someone into entering a code on a real sign-in page, which signs in the attacker's device |
| DMARC, SPF, DKIM | Email settings that let receivers check a message really came from the domain it claims |
| EDR (endpoint detection and response) | Software on laptops and servers that records and flags suspicious activity |
| HSM (hardware security module) | A tamper-resistant device that holds signing and encryption keys |
| Identity provider (IdP) | The system that handles sign-in and MFA for staff or customers |
| Jump host | A tightly controlled server that admins must go through to reach sensitive systems |
| Kill chain | Lockheed Martin's seven steps of an intrusion, from reconnaissance to actions on objectives |
| KYC (know your customer) | Checking a customer's identity, for example with an ID card and a selfie |
| Ledger | The record of every account balance and every posting that changed it |
| Lockfile | A file that pins the exact versions of every dependency, so builds do not change silently |
| MENA | The Middle East and North Africa |
| Maker-checker | One person prepares a change or payment, a second person approves it |
| MFA (multi-factor authentication) | Logging in with more than a password, such as a code, a prompt or a key |
| MFA fatigue | Spamming someone with MFA prompts until they approve one |
| npm | The main package registry for JavaScript code |
| Number matching | An MFA prompt that makes the user type a number shown on the login screen, which stops blind approvals |
| OWASP | An open community that publishes widely used application security guides, such as the API Security Top 10 |
| OTP (one-time password) | A short code valid for one login |
| Overlay | A fake screen that malware draws on top of a real app |
| Phishing-resistant MFA | MFA that cannot be tricked into working for a fake site, such as security keys and passkeys (FIDO) |
| Post-quantum cryptography | Encryption designed to stay safe against future quantum computers |
| RASP (runtime application self-protection) | Code inside an app that detects tampering, hooking or emulators while it runs |
| Reconciliation | Matching your own records against an outside statement to find differences |
| SAML | A standard for passing sign-in information between systems |
| SBOM (software bill of materials) | A list of every component inside a piece of software |
| SIEM | The central system where a SOC collects and searches logs |
| SOC (security operations center) | The team that monitors alerts and responds to attacks |
| SDK (software development kit) | Third-party code built into an app, for example for analytics or fraud checks |
| SDLC (software development lifecycle) | The stages software goes through: design, code, build, deploy, run |
| Short-lived credentials | Access keys that expire within minutes or hours, so a stolen one is soon useless |
| SWIFT | The messaging network banks use to send international payment instructions |
| Trust boundary | The point where data passes between parts of a system that trust each other differently |
| UEBA (user and entity behavior analytics) | Tools that flag when a user or system behaves unlike its normal pattern |
| WAF (web application firewall) | A filter in front of a web app or API that blocks common attacks |
| Webhook | A message a partner's system sends to yours automatically when something happens |
