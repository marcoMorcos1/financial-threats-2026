# Core banking: attack scenario

One attack walked through the Cyber Kill Chain, at defensive level. See `../method.md` for the format.

---

## Scenario 5: Stolen operator access used to send fraudulent payment messages

**Boundary:** TB2 (corporate IT to payment operations), with impact at TB3 and TB4
**Threats:** C-07, C-08, C-10, C-11, C-13, C-14
**Actor type:** state-sponsored financial theft in the style of APT38 (A02, A03)

**In short:** an attacker gets malware onto a payment operator's corporate laptop through a lure sent over a professional network. They watch quietly, capture the operator's credentials, cross into the payment zone, and send payment messages that the receiving banks accept as genuine. They then alter records so reconciliation does not flag the transfers, and may destroy data to slow the response.

| Phase | What happens | ATT&CK | Where it shows up |
|---|---|---|---|
| 1. Reconnaissance | The attacker identifies staff who work in payment operations, for example from professional profiles | T1591 (our mapping) | Mostly invisible |
| 2. Weaponization | A believable lure is prepared, such as a job offer with a document attached | T1566.003 | Invisible |
| 3. Delivery | The lure is sent through a professional networking service, outside the bank's email filters | T1566.003 | Hard to see: it never passes the email gateway. Endpoint protection is the first real chance. |
| 4. Exploitation | The employee opens the file on their corporate laptop | T1204.002 | **Endpoint detection (EDR): an office or archive file starting a script or new process** |
| 5. Installation | A backdoor stays on the laptop and records keystrokes, capturing the operator's credentials | T1056.001 | EDR: new persistence, keylogger behavior |
| 6. Command and control | The backdoor talks to the attacker over normal web traffic. Using the captured credentials, the attacker logs in to the jump hosts. | T1071.001, T1078 (our mapping) | **Privileged access logs: an operator login from a workstation, time or pattern that does not match that operator** |
| 7. Actions on objectives | The attacker creates payment messages to accounts they control, then alters local records and confirmations so the gap does not show, and may wipe systems to slow the investigation | T1565.002, T1565.001, T1070.004, T1485, T1657 | **Messaging gateway: messages outside normal hours, to new beneficiaries, or above normal volume. Reconciliation against network statements: messages the network saw that the bank's records do not show** |

**Where to break the chain** (feeds Part 3):
- Give payment operators dedicated workstations with no email or web browsing, so a phishing lure cannot land where payments are made. *(Phases 3 to 6, C-12)*
- Require phishing-resistant MFA and session recording on jump hosts; alert on any operator login from an unexpected source. *(Phase 6, C-07, C-09)*
- Require two people to release payments above a threshold, with the second check done on a separate system. *(Phase 7, C-08)*
- Reconcile against statements that come straight from the network to a team outside payment operations, so an attacker inside the payment zone cannot alter both sides. *(Phase 7, C-14)*
- Alert on deletion of logs or files in the payment zone; treat it as a possible active theft, not housekeeping. *(Phase 7)*
