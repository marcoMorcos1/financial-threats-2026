# Core banking: threat actors mapped to MITRE ATT&CK

All IDs checked against MITRE ATT&CK v20.1 (Enterprise). See `../method.md` for the evidence key.

## Actors in scope

| Actor | Why it matters | Part 1 / sources.md |
|---|---|---|
| APT38 (G0082) | State-sponsored theft from banks, including manipulation of payment messages and records | A02, A03, A04 |
| Ransomware crews | Ransomware is a third of the malware seen in attacks on Egypt; payment systems are high-value targets for extortion | E01 |
| MuddyWater (G0069) | Active in the region; phishing and internal spearphishing to spread inside networks | A06 |

## Mapping

| Tactic | Technique | Actor | Evidence | Threats |
|---|---|---|---|---|
| Reconnaissance | T1591 Gather Victim Org Information | APT38-style operation | Our mapping (finding payment staff before targeting them) | C-07 |
| Initial access | T1566.003 Phishing: Spearphishing via Service | APT38 | ATT&CK documents | C-07 |
| Initial access | T1566.001 Phishing: Spearphishing Attachment | APT38, MuddyWater | ATT&CK documents | C-07 |
| Initial access | T1189 Drive-by Compromise | APT38 | ATT&CK documents | C-07 |
| Execution | T1204.002 User Execution: Malicious File | APT38, MuddyWater | ATT&CK documents | C-07 |
| Lateral movement | T1534 Internal Spearphishing | MuddyWater | ATT&CK documents | C-07, C-12 |
| Credential access | T1056.001 Input Capture: Keylogging | APT38 | ATT&CK documents | C-07, C-10 |
| Credential access | T1110 Brute Force | APT38 | ATT&CK documents | C-07 |
| Initial access, persistence | T1078 Valid Accounts (operator credentials) | APT38-style operation | Our mapping (ATT&CK lists only the Local and Cloud Accounts sub-techniques for APT38) | C-07, C-09 |
| Command and control | T1071.001 Application Layer Protocol: Web Protocols | APT38 | ATT&CK documents | C-07 |
| Command and control | T1219.002 Remote Access Tools: Remote Desktop Software | MuddyWater | ATT&CK documents | C-12 |
| Impact | T1565.002 Data Manipulation: Transmitted Data Manipulation | APT38 | ATT&CK documents | C-08, C-13 |
| Impact | T1565.001 Data Manipulation: Stored Data Manipulation | APT38 | ATT&CK documents | C-14, C-20 |
| Impact | T1565.003 Data Manipulation: Runtime Data Manipulation | APT38 | ATT&CK documents | C-08 |
| Stealth | T1070.004 Indicator Removal: File Deletion | APT38 | ATT&CK documents | C-09, C-14 |
| Impact | T1485 Data Destruction | APT38 | ATT&CK documents | C-11 |
| Impact | T1561.002 Disk Wipe: Disk Structure Wipe | APT38 | ATT&CK documents | C-11 |
| Impact | T1486 Data Encrypted for Impact | APT38; ransomware crews | ATT&CK documents (APT38); our mapping (ransomware crews, E01) | C-11 |
| Impact | T1657 Financial Theft | APT38 | ATT&CK documents | C-07, C-08, C-13 |

## Gaps

- **Maker-checker bypass** (one person creating and releasing a payment) is a process weakness, not a technique. It is covered in the internal processes model.
- **Reconciliation tampering (C-14)** maps to stored data manipulation, but the more useful defense is structural: reconcile against statements the attacker cannot reach. See Scenario 5.
