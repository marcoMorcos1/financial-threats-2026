# Internal processes: threat actors mapped to MITRE ATT&CK

All IDs checked against MITRE ATT&CK v20.1 (Enterprise). See `../method.md` for the evidence key.

## Actors in scope

| Actor | Why it matters | Part 1 / sources.md |
|---|---|---|
| Business email compromise (BEC) fraudsters | Use impersonation, not malware, to redirect payments | Our mapping; no group-level ATT&CK entry used |
| Scattered Spider (G1015) | ATT&CK documents its help-desk social engineering, MFA abuse and mailbox rules | A07 |
| Insiders | Legitimate users abusing their own access; ATT&CK covers this only partly | Our mapping |

## Mapping

| Tactic | Technique | Actor | Evidence | Threats |
|---|---|---|---|---|
| Reconnaissance | T1591.004 Gather Victim Org Information: Identify Roles | BEC fraudsters | Our mapping | I-01, I-04 |
| Reconnaissance | T1589.002 Gather Victim Identity Information: Email Addresses | BEC fraudsters | Our mapping | I-01 |
| Reconnaissance | T1598.004 Phishing for Information: Spearphishing Voice | Scattered Spider | ATT&CK documents | I-04, I-07 |
| Resource development | T1583.001 Acquire Infrastructure: Domains (lookalike domains) | BEC fraudsters | Our mapping | I-01 |
| Resource development | T1586.002 Compromise Accounts: Email Accounts (the vendor's mailbox) | BEC fraudsters | Our mapping | I-01, I-02 |
| Stealth | T1684.001 Social Engineering: Impersonation (replaces revoked T1656) | Scattered Spider; BEC fraudsters | ATT&CK documents (Scattered Spider); our mapping (BEC) | I-01, I-06, I-07 |
| Stealth | T1684.002 Social Engineering: Email Spoofing | BEC fraudsters | Our mapping | I-01 |
| Credential access | T1621 Multi-Factor Authentication Request Generation | Scattered Spider | ATT&CK documents | I-11 |
| Persistence | T1098 Account Manipulation | Scattered Spider | ATT&CK documents | I-08 |
| Persistence | T1556.006 Modify Authentication Process: Multi-Factor Authentication | Scattered Spider | ATT&CK documents | I-08 |
| Initial access, persistence | T1078 Valid Accounts | Scattered Spider; insiders | ATT&CK documents (Scattered Spider); our mapping (insiders) | I-07, I-12, I-13 |
| Collection | T1114 Email Collection | Scattered Spider | ATT&CK documents | I-02 |
| Stealth | T1564.008 Hide Artifacts: Email Hiding Rules | Scattered Spider; BEC fraudsters | ATT&CK documents (Scattered Spider); our mapping (BEC) | I-02 |
| Impact | T1565.001 Data Manipulation: Stored Data Manipulation (vendor master, payment files) | Insiders | Our mapping | I-14, I-20 |
| Impact | T1657 Financial Theft | Scattered Spider; BEC fraudsters | ATT&CK documents (Scattered Spider); our mapping (BEC) | I-01, I-24 |

## Gaps

- **Process failures are not techniques.** A checker approving without looking (I-18), or one person holding both roles (I-13), has no ATT&CK ID. These threats are real, but they are found by auditing the process, not by matching techniques.
- **Insider threat** is only partly covered by ATT&CK. Detection relies on comparing actions with the person's role and normal behavior.
