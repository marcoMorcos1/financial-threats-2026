# Core banking: STRIDE threats

Six threats at each of the four trust boundaries in `architecture.md`. Ratings use the matrix in `../method.md`.

## TB1: Channels to core

| ID | STRIDE | Threat | Element | Likelihood / Impact | Rating | Link |
|---|---|---|---|---|---|---|
| C-01 | Spoofing | A compromised channel system calls the integration layer as a trusted channel, because the core trusts any internal caller | F1 | M / H | **High** | |
| C-02 | Tampering | Transaction details are altered between a channel and the core | F1 | L / H | Medium | A03 |
| C-03 | Repudiation | A disputed transaction cannot be traced from channel to ledger because the systems use different IDs | F1, core | M / M | Medium | |
| C-04 | Information disclosure | The integration layer returns bulk customer data to channels that need only a few fields | Integration layer | M / H | **High** | |
| C-05 | Denial of service | A flood on one channel passes through to the core, or a core outage takes every channel down at once | Integration layer, core | M / H | **High** | |
| C-06 | Elevation of privilege | A channel's service account can perform admin actions in the core, such as changing limits or opening accounts | Integration layer | M / H | **High** | |

## TB2: Corporate IT to payment operations

| ID | STRIDE | Threat | Element | Likelihood / Impact | Rating | Link |
|---|---|---|---|---|---|---|
| C-07 | Spoofing | An attacker uses an operator's stolen credentials, captured on the corporate network, to log in to the jump hosts | F3 | H / H | **High** | A03, Scenario 5 |
| C-08 | Tampering | An attacker with operator access creates or alters payment messages before they are signed and sent | F4, messaging gateway | M / H | **High** | A03, Scenario 5 |
| C-09 | Repudiation | Operators share accounts or sessions are not recorded, so no one can prove who released a payment | Jump hosts, gateway | M / H | **High** | |
| C-10 | Information disclosure | Malware on an operator's workstation records keystrokes and screens, exposing credentials and payment templates | Operator workstation | M / H | **High** | A03 |
| C-11 | Denial of service | Ransomware or wiper malware in the payment zone stops payments, or is used to slow down the investigation after a theft | Payment zone | M / H | **High** | A03, E01 |
| C-12 | Elevation of privilege | Weak separation lets corporate IT admin accounts reach payment systems without going through privileged access controls | Network, jump hosts | M / H | **High** | |

## TB3: Bank to external payment networks

| ID | STRIDE | Threat | Element | Likelihood / Impact | Rating | Link |
|---|---|---|---|---|---|---|
| C-13 | Spoofing | Fraudulent messages sent with the bank's own valid keys look genuine to the receiving banks | F6 | M / H | **High** | A03, Scenario 5 |
| C-14 | Tampering | Incoming confirmations or statements are altered inside the bank so the fraud does not show in reconciliation | F6, F9 | M / H | **High** | A03 |
| C-15 | Repudiation | The bank cannot show which internal user approved a message that left for the network | Gateway logs | L / H | Medium | |
| C-16 | Information disclosure | Payment messages, which contain customer data, are exposed through a misconfigured interface or archive | Messaging gateway | L / H | Medium | |
| C-17 | Denial of service | Loss of network connectivity or HSM failure stops settlement | F6, F7, HSM | L / H | Medium | |
| C-18 | Elevation of privilege | Gateway admin rights allow changing routing rules or signing configuration without a second approval | Messaging gateway | L / H | Medium | |

## TB4: Core to batch, files and reconciliation

| ID | STRIDE | Threat | Element | Likelihood / Impact | Rating | Link |
|---|---|---|---|---|---|---|
| C-19 | Spoofing | Files are placed on the transfer server that look as if they came from the core, because files are not signed | F8 | L / H | Medium | |
| C-20 | Tampering | End-of-day or payment files are changed at rest before they are processed | F8, file transfer | M / H | **High** | A03 |
| C-21 | Repudiation | Reconciliation exceptions are cleared without a record of who cleared them and why | Reconciliation | M / M | Medium | |
| C-22 | Information disclosure | The data warehouse holds full customer and transaction history with broad access, making it an exfiltration target | Data warehouse | M / H | **High** | E01 |
| C-23 | Denial of service | File transfer failures delay reconciliation, which delays the discovery of fraud | File transfer | M / M | Medium | |
| C-24 | Elevation of privilege | Batch jobs run with broad rights, so whoever can edit a job script can write to the core | Batch jobs | L / H | Medium | |

## Summary

| Rating | Count | IDs |
|---|---|---|
| High | 14 | C-01, 04, 05, 06, 07, 08, 09, 10, 11, 12, 13, 14, 20, 22 |
| Medium | 10 | C-02, 03, 15, 16, 17, 18, 19, 21, 23, 24 |
| Low | 0 | |

All six threats at **TB2** rate High. ATT&CK documents APT38 getting in through phishing on ordinary staff systems and later altering payment messages (A03). Crossing from the corporate network into payment operations is the step in between, so the line between those two zones is where this model puts its weight.
