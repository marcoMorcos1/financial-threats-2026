# Internal processes: STRIDE threats

Six threats at each of the four trust boundaries in `architecture.md`. Ratings use the matrix in `../method.md`. Here STRIDE is applied to people and process steps as well as systems.

## TB1: Outside parties to staff

| ID | STRIDE | Threat | Element | Likelihood / Impact | Rating | Link |
|---|---|---|---|---|---|---|
| I-01 | Spoofing | An attacker poses as a vendor, from a lookalike domain or the vendor's own hacked mailbox, and asks to change the vendor's bank details | F1, maker | H / H | **High** | Scenario 6 |
| I-02 | Tampering | A real invoice is altered (new account number) in a compromised mailbox before it reaches the bank | F1 | M / H | **High** | |
| I-03 | Repudiation | Requests made by phone or chat leave no record, so no one can later show what was asked and by whom | F1 | M / M | Medium | |
| I-04 | Information disclosure | Staff tell callers posing as vendors or auditors about payment dates, approvers or processes | F1 | M / M | Medium | |
| I-05 | Denial of service | A flood of fake requests or complaints buries the real fraudulent request | F1 | L / M | Low | |
| I-06 | Elevation of privilege | Someone posing as a senior executive pressures staff to skip the normal process ("urgent, confidential payment") | F1, maker | M / H | **High** | |

## TB2: Staff to identity and help desk

| ID | STRIDE | Threat | Element | Likelihood / Impact | Rating | Link |
|---|---|---|---|---|---|---|
| I-07 | Spoofing | A caller impersonates an employee to the help desk and gets their password or MFA reset | F2, help desk | H / H | **High** | A07 |
| I-08 | Tampering | After a reset, the attacker registers their own MFA device so the account stays theirs | Identity | M / H | **High** | A07 |
| I-09 | Repudiation | Resets are not logged with the verification used, so a fraudulent reset cannot be traced | Help desk | M / M | Medium | |
| I-10 | Information disclosure | The help desk confirms usernames, roles or account details during a call | Help desk | M / M | Medium | |
| I-11 | Denial of service | MFA prompt spam or deliberate lockouts stop staff from working | Identity | M / M | Medium | H05 |
| I-12 | Elevation of privilege | People who change roles keep their old access, and leavers' accounts stay active | Identity | M / H | **High** | |

## TB3: Maker to checker

| ID | STRIDE | Threat | Element | Likelihood / Impact | Rating | Link |
|---|---|---|---|---|---|---|
| I-13 | Spoofing | One person acts as both maker and checker, using a shared or second account | F4 | M / H | **High** | |
| I-14 | Tampering | Vendor master data is changed outside the workflow, through an admin screen or directly in the database | Vendor master | M / H | **High** | |
| I-15 | Repudiation | Approvals are given by email or chat ("OK, go ahead") instead of in the workflow, leaving no reliable trail | F4 | M / M | Medium | |
| I-16 | Information disclosure | The full vendor list, with bank details, is visible to or exportable by too many people | Vendor master | L / M | Low | |
| I-17 | Denial of service | The workflow tool is down on a deadline, so payments go out through an emergency path that skips checks | Workflow | L / H | Medium | |
| I-18 | Elevation of privilege | The checker approves without seeing what actually changed, or payments are split to stay under the approval threshold | F4 | M / H | **High** | |

## TB4: Business systems to payment execution

| ID | STRIDE | Threat | Element | Likelihood / Impact | Rating | Link |
|---|---|---|---|---|---|---|
| I-19 | Spoofing | A payment file is uploaded to the bank system by someone other than the authorized user, through shared credentials | F6 | L / H | Medium | |
| I-20 | Tampering | A payment file is altered between export from the business system and upload to the payment system | F6 | M / H | **High** | |
| I-21 | Repudiation | Payments on the bank side cannot be matched to approvals on the business side | F6 | M / M | Medium | |
| I-22 | Information disclosure | Payment files containing vendor and staff bank details are left in shared folders | F6 | M / M | Medium | |
| I-23 | Denial of service | The payment system is unavailable on a critical day, such as payroll | Payment execution | L / M | Low | |
| I-24 | Elevation of privilege | An admin on the payment system can add payees and release payments alone | Payment execution | M / H | **High** | |

## Summary

| Rating | Count | IDs |
|---|---|---|
| High | 11 | I-01, 02, 06, 07, 08, 12, 13, 14, 18, 20, 24 |
| Medium | 10 | I-03, 04, 09, 10, 11, 15, 17, 19, 21, 22 |
| Low | 3 | I-05, 16, 23 |

The High threats share one pattern: a legitimate person, using a legitimate system, does something they should not, because the process did not force a check. Controls here are as much about process design (callbacks, separation of duties, visible changes) as about technology.
