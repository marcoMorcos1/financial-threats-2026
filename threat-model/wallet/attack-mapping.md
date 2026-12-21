# Reference wallet: threat actors mapped to MITRE ATT&CK

All IDs checked against MITRE ATT&CK v20.1 (Enterprise). See `../method.md` for how to read the evidence column.

**Evidence key**
- **ATT&CK documents:** the actor's ATT&CK page lists this technique.
- **Our mapping:** a source describes the behavior in words; the technique ID is our choice.

## Actors in scope

| Actor | Why it matters for a wallet | Part 1 / sources.md |
|---|---|---|
| Financially motivated crews using automated tooling (for example, ARTEX operators) | Most finance breaches are external and for money; automation speeds up the old ways in | A01, C01, C01c |
| Scattered Spider (G1015) | ATT&CK's best-documented user of MFA fatigue and help-desk social engineering; added as the reference actor for Scenario 1 | A07 |
| APT38 (G0082) | State-sponsored financial theft; uses malicious npm packages and cloud accounts | A02, A03 |
| Evilnum (G0120) | Targets fintech staff with spearphishing; steals session cookies | A05 |
| MuddyWater (G0069) | Active in Egypt; exploits public-facing apps and harvests credentials from files | A06 |

## Mapping

| Tactic | Technique | Actor | Evidence | Wallet threats |
|---|---|---|---|---|
| Reconnaissance | T1595.002 Vulnerability Scanning | ARTEX operators | Our mapping (C01) | W-04, W-06 |
| Reconnaissance | T1598.003 Phishing for Information: Spearphishing Link | Scattered Spider | ATT&CK documents | W-19 |
| Reconnaissance | T1598.004 Phishing for Information: Spearphishing Voice | Scattered Spider | ATT&CK documents | W-19 |
| Initial access | T1190 Exploit Public-Facing Application | ARTEX operators | Our mapping (C01c) | W-04, W-06 |
| Initial access | T1190 Exploit Public-Facing Application | MuddyWater | ATT&CK documents | W-04, W-06 |
| Initial access | T1195.001 Compromise Software Dependencies and Development Tools | APT38 | ATT&CK documents | W-20 |
| Initial access | T1566.002 Phishing: Spearphishing Link | Evilnum, MuddyWater | ATT&CK documents | W-19 |
| Initial access | T1078.004 Valid Accounts: Cloud Accounts | Scattered Spider, APT38 | ATT&CK documents | W-12, W-19 |
| Execution | T1059.007 Command and Scripting Interpreter: JavaScript | Evilnum | ATT&CK documents | W-20 |
| Execution | T1677 Poisoned Pipeline Execution | APT38 | ATT&CK documents | W-20 |
| Credential access | T1621 Multi-Factor Authentication Request Generation | Scattered Spider | ATT&CK documents | W-19 |
| Credential access | T1110.004 Brute Force: Credential Stuffing | Financially motivated crews | Our mapping (C03) | W-01 |
| Credential access | T1552.001 Unsecured Credentials: Credentials In Files | ARTEX operators | Our mapping (C01c, hardcoded credentials in JavaScript) | W-22 |
| Credential access | T1552.001 Unsecured Credentials: Credentials In Files | MuddyWater, Scattered Spider | ATT&CK documents | W-22 |
| Credential access | T1552.004 Unsecured Credentials: Private Keys | APT38 | ATT&CK documents | W-22 |
| Credential access | T1606.002 Forge Web Credentials: SAML Tokens | ARTEX operators | Our mapping (C01c, unsigned SAML assertions) | W-19 |
| Credential access | T1539 Steal Web Session Cookie | Evilnum, Scattered Spider | ATT&CK documents | W-01, W-19 |
| Persistence | T1098 Account Manipulation | Scattered Spider | ATT&CK documents | W-21, W-24 |
| Persistence | T1556.006 Modify Authentication Process: Multi-Factor Authentication | Scattered Spider | ATT&CK documents | W-19 |
| Stealth | T1684.001 Impersonation | Scattered Spider | ATT&CK documents | W-19 |
| Collection | T1530 Data from Cloud Storage | Scattered Spider | ATT&CK documents | W-10, W-16 |
| Impact | T1565.002 Data Manipulation: Transmitted Data Manipulation | APT38 | ATT&CK documents | W-14 |
| Impact | T1486 Data Encrypted for Impact | APT38 | ATT&CK documents | W-17 |
| Impact | T1657 Financial Theft | Scattered Spider, APT38 | ATT&CK documents | W-19, W-24 |

## Gaps

- **Customer account takeover (W-01)** is fraud against customers rather than an intrusion into the company, and ATT&CK Enterprise covers it only partly. Credential stuffing and session theft are the closest techniques.
- **Webhook forgery (W-07)** and **broken object-level authorization (W-04)** are application flaws. ATT&CK covers their exploitation (T1190) but not the specific flaw. The OWASP API Security Top 10 is the better reference for developers: API1 and API3 cover these flaws (D01, used in Part 3).
