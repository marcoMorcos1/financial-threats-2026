# Core banking: controls and the SOC view

Same format as the wallet. EG-FinCSF links are our mapping; read the control before relying on it. Thresholds are starting points to tune.

| # | Phase | Control | Stops | Log source | Detection (SOC view) | EG-FinCSF v2.0 |
|---|---|---|---|---|---|---|
| C-C1 | Design | Separate payment operations zone: dedicated operator workstations with no email or web, reachable only through jump hosts | C-07, C-10, C-12, Scenario 5 | Firewall and network logs, privileged access logs | Any connection into the payment zone that does not come through a jump host | 4.7 Network Security (sub-domain); 4.1.5.h Privileged Access Management |
| C-C2 | Design | Two people to release payments above a threshold, with the second check on a separate system | C-08, C-13, Scenario 5 | Messaging gateway, payment hub | Payment released with the same user as maker and checker; approval seconds after creation | 4.1.5.d IAM Standard (segregation of duties) |
| C-C3 | Design | Channels call the core only through the integration layer, each with its own least-privilege identity | C-01, C-06 | Integration layer logs | A channel identity calling a core function outside its allowed list | 4.8.5.f Intersystem Integration and Connection Standard; 4.1.5.i Shared, Service, and Local Accounts Management |
| C-C4 | Build | Signed files and integrity checks for end-of-day and payment files; batch jobs and scripts under change control | C-19, C-20, C-24 | File transfer logs, change records | File arriving without a valid signature; job script changed outside an approved change | 4.8.5.n Data Integrity Monitoring |
| C-C5 | Deploy | Phishing-resistant MFA and session recording on jump hosts and gateway admin | C-07, C-09, C-18 | Privileged access logs, session recordings | Operator login from an unexpected workstation, time or network; gateway configuration change without a ticket | 4.1.6.b Privileged Access Management (PAM); 4.1.6.e Multi-Factor Authentication |
| C-C6 | Run | Endpoint detection on all corporate and operator machines | C-07, C-10, Scenario 5 | EDR | Office or archive file starting a script; keylogger or new persistence on a payment operator's laptop | 3.1.6.c Endpoint Detection and Response Integration (EDR) |
| C-C7 | Run | Monitor payment messages for new beneficiaries, out-of-hours sending and unusual volume | C-08, C-13 | Messaging gateway, payment hub | Message to a beneficiary never paid before, outside business hours, or above daily norms | 3.1.5.b Real-Time Monitoring |
| C-C8 | Run | Independent reconciliation: network statements go straight to a team outside payment operations | C-14, C-21, Scenario 5 | Reconciliation system | Any message in the network statement with no matching internal record | (no direct control found; closest: 2.5 Cyber Resilience) |
| C-C9 | Run | Alert on deletion of logs or files in the payment zone; keep logs where payment-zone admins cannot delete them | C-09, C-11, C-14 | SIEM, server logs | Log or file deletion on payment systems; logging stopped on any payment host | 3.1.5.e Security Logs Protection |
| C-C10 | Run | Tested, isolated backups and recovery for payment systems | C-11, C-17 | Backup system | Backup job failures; unexpected encryption activity on file shares | 2.5 Cyber Resilience (sub-domain) |

## Detection sketches

**Operator login anomaly (C-C5, Scenario 5)**
```
FOR each login to a payment-zone jump host:
  IF the source workstation is not the operator's assigned workstation
     OR the time is outside the operator's normal hours
     OR the operator's corporate laptop raised an EDR alert in the last 7 days
  THEN alert (high) and require a second approval for any release in that session
```

**Reconciliation gap (C-C8, Scenario 5)**
```
DAILY, for each outgoing message in the network's own statement:
  look for a matching internal record (amount, beneficiary, reference)
  IF none found, or the internal record was modified after sending
  THEN alert (critical) to the reconciliation team and the SOC at the same time
```
