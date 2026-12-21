# Mobile banking: threat actors mapped to MITRE ATT&CK

All IDs checked against MITRE ATT&CK v20.1. Customer-phone techniques come from **ATT&CK for Mobile**; API and backend techniques from **ATT&CK for Enterprise**. See `../method.md` for the evidence key.

## Actors in scope

| Actor | Why it matters | Part 1 / sources.md |
|---|---|---|
| Android banking trojan operators | Banking trojan attacks rose sharply in 2025, and modern families take over the device instead of just stealing passwords | H07, H08 |
| Financially motivated crews using automated tooling (for example, ARTEX operators) | Automated scanning and exploitation of APIs, at machine speed | C01, C01c |
| Scattered Spider (G1015) | Uses mobile phishing (SMS) to reach victims | A07 |

## Example malware (ATT&CK for Mobile)

ATT&CK documents several banking trojans with the capabilities in Scenario 3. These are named here as examples of malware families, not victims.

| ATT&CK software | Documented techniques used in this model |
|---|---|
| Crocodilus (S9004) | T1417.002, T1453, T1516, T1636.004, T1626.001, T1513, T1582 |
| GodFather (S1231) | T1660, T1453, T1516, T1636.004, T1655.001, T1582 |
| SharkBot (S1055) | T1417.002, T1516, T1517, T1636.004 |
| Cerberus (S0480) | T1417.002, T1516, T1636.004, T1628.001, T1655.001 |
| BRATA (S1094) | T1417.002, T1516, T1663 |

## Mapping

| Domain | Tactic | Technique | Actor or malware | Evidence | Threats |
|---|---|---|---|---|---|
| Mobile | Initial access | T1660 Phishing | GodFather; Scattered Spider | ATT&CK documents | M-13 |
| Mobile | Defense evasion | T1655.001 Masquerading: Match Legitimate Name or Location | GodFather, Cerberus | ATT&CK documents | M-13 |
| Mobile | Privilege escalation | T1626.001 Abuse Elevation Control Mechanism: Device Administrator Permissions | Crocodilus | ATT&CK documents | M-06 |
| Mobile | Credential access, collection | T1453 Abuse Accessibility Features | Crocodilus, GodFather | ATT&CK documents | M-02, M-06 |
| Mobile | Credential access, collection | T1417.002 Input Capture: GUI Input Capture (overlays) | Crocodilus, SharkBot, Cerberus, BRATA | ATT&CK documents | M-01 |
| Mobile | Collection | T1636.004 Protected User Data: SMS Messages | Crocodilus, GodFather, SharkBot, Cerberus | ATT&CK documents | M-04 |
| Mobile | Collection, credential access | T1517 Access Notifications | SharkBot | ATT&CK documents | M-04 |
| Mobile | Collection | T1513 Screen Capture | Crocodilus | ATT&CK documents | M-04 |
| Mobile | Defense evasion | T1628.001 Hide Artifacts: Suppress Application Icon | Cerberus | ATT&CK documents | M-06 |
| Mobile | Command and control | T1663 Remote Access Software | BRATA | ATT&CK documents | M-02 |
| Mobile | Defense evasion, impact | T1516 Input Injection | Crocodilus, GodFather, SharkBot, Cerberus, BRATA | ATT&CK documents | M-02 |
| Mobile | Impact | T1582 SMS Control | Crocodilus, GodFather, SharkBot, Cerberus | ATT&CK documents | M-04 |
| Mobile | Initial access | T1474.001 Supply Chain Compromise: Compromise Software Dependencies and Development Tools | (no example chosen) | Technique only | M-14 |
| Enterprise | Reconnaissance | T1595.002 Vulnerability Scanning | ARTEX operators | Our mapping (C01) | M-10, M-12 |
| Enterprise | Initial access | T1190 Exploit Public-Facing Application | ARTEX operators | Our mapping (C01c) | M-10, M-12 |
| Enterprise | Credential access | T1110.004 Brute Force: Credential Stuffing | Financially motivated crews | Our mapping (C03) | M-07 |
| Enterprise | Collection | T1119 Automated Collection | ARTEX operators | Our mapping (C01) | M-10 |
| Enterprise | Exfiltration | T1020 Automated Exfiltration | ARTEX operators | Our mapping (C01) | M-10 |
| Enterprise | Impact | T1499.003 Endpoint Denial of Service: Application Exhaustion Flood | Automated traffic | Our mapping | M-11 |

## Gaps

- **On-device fraud (M-02, M-03)** ends with a transfer inside the bank's own systems. ATT&CK for Mobile describes the malware's side well, but the fraud itself is best detected with transaction and behavior analytics, which sit outside ATT&CK.
- **API flaws (M-10, M-12)** map to T1190 only. The OWASP API Security Top 10 is the developer reference for the specific flaws: API1 and API3 (D01, used in Part 3).
