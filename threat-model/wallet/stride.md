# Reference wallet: STRIDE threats

Six threats at each of the four trust boundaries in `architecture.md`. Ratings use the matrix in `../method.md` (L = Low, M = Medium, H = High). The last column links to the evidence in Part 1 (`sources.md` IDs) or to a scenario.

## TB1: Customer's phone to cloud edge

| ID | STRIDE | Threat | Element | Likelihood / Impact | Rating | Link |
|---|---|---|---|---|---|---|
| W-01 | Spoofing | An attacker logs in as a customer using stolen or reused passwords and a tricked or intercepted OTP | F1, identity service | H / H | **High** | C03, H06 |
| W-02 | Tampering | A modified app or intercepted request changes the amount or recipient of a transfer, and the server trusts the client's values | F1, payments service | M / H | **High** | |
| W-03 | Repudiation | A customer disputes a transfer, and the logs cannot show which bound device and session approved it | Identity and payments logs | M / M | Medium | |
| W-04 | Information disclosure | The API returns another customer's data because it checks that a user is logged in but not that the record is theirs (broken object-level authorization) | API gateway, services | H / H | **High** | C01c, H01 |
| W-05 | Denial of service | Bots flood login and OTP endpoints, exhausting capacity and the SMS budget | API gateway, notification service | M / M | Medium | |
| W-06 | Elevation of privilege | An internal or debug endpoint is reachable from the internet, or the API lets a user set fields such as their own limit or role | API gateway, services | M / H | **High** | C01c |

## TB2: Cloud apps to third-party providers

| ID | STRIDE | Threat | Element | Likelihood / Impact | Rating | Link |
|---|---|---|---|---|---|---|
| W-07 | Spoofing | A forged webhook pretends to be the KYC vendor or card processor ("KYC passed", "card authorized") because callbacks are not signed or verified | F4, F5 | M / H | **High** | |
| W-08 | Tampering | A compromised vendor sends altered or malicious data that the wallet accepts without validation | F4, F5, F6 | L / H | Medium | H02 |
| W-09 | Repudiation | The wallet cannot prove what a vendor returned (for example, a KYC decision) because responses are not stored | Onboarding service | M / M | Medium | |
| W-10 | Information disclosure | A vendor breach leaks customers' ID documents and selfies, or the wallet sends vendors more data than they need | F4, KYC vendor | M / H | **High** | H02, E02 |
| W-11 | Denial of service | The SMS provider fails and customers cannot receive OTPs, so they cannot log in or pay | F7, SMS provider | M / M | Medium | |
| W-12 | Elevation of privilege | Stolen vendor API credentials let an attacker call the wallet's partner endpoints with the vendor's privileges | F4, F5, F6 | M / H | **High** | C01c, H02 |

## TB3: Cloud to own data center

| ID | STRIDE | Threat | Element | Likelihood / Impact | Rating | Link |
|---|---|---|---|---|---|---|
| W-13 | Spoofing | A compromised cloud service impersonates the payments service to the ledger, because services do not authenticate each other | F8 | L / H | Medium | |
| W-14 | Tampering | Posting messages are altered or replayed between cloud and ledger, creating duplicate or changed credits | F8 | L / H | Medium | A03 |
| W-15 | Repudiation | Payments service records and ledger entries disagree, and there is no shared transaction ID to reconcile them | Payments service, ledger | M / H | **High** | |
| W-16 | Information disclosure | Ledger data or backups are readable from the cloud with broad, shared credentials | Ledger, private link | L / H | Medium | |
| W-17 | Denial of service | The private link fails, or ransomware hits the data center, and every transfer stops | Private link, ledger | M / H | **High** | E01 |
| W-18 | Elevation of privilege | An over-privileged cloud service account can run admin functions on the ledger, such as direct balance adjustments | Ledger | M / H | **High** | |

## TB4: Build and admin plane to production

| ID | STRIDE | Threat | Element | Likelihood / Impact | Rating | Link |
|---|---|---|---|---|---|---|
| W-19 | Spoofing | An attacker takes over a support agent's account through phishing and MFA fatigue, then uses the back-office as that agent | F11, workforce IdP | H / H | **High** | C03, H05, Scenario 1 |
| W-20 | Tampering | A malicious open source dependency, or a change to the pipeline itself, injects code into the build | F12, CI/CD | M / H | **High** | H03, H04, A03, Scenario 2 |
| W-21 | Repudiation | Back-office actions (device reset, phone change, limit change) are not logged per agent, or agents share accounts | Back-office portal | M / H | **High** | |
| W-22 | Information disclosure | CI/CD secrets (cloud deploy keys, signing keys) leak through build logs, environment variables or the repository | CI/CD, secrets | H / H | **High** | H04, C01c |
| W-23 | Denial of service | An attacker with pipeline access deletes images or pushes broken releases, or locks admins out | CI/CD, registry | L / H | Medium | |
| W-24 | Elevation of privilege | A support role can move money (raise limits, approve transfers) without a second approval, or the CI runner has full admin rights on the cluster | Back-office, CI/CD | M / H | **High** | |

## Summary

| Rating | Count | IDs |
|---|---|---|
| High | 15 | W-01, 02, 04, 06, 07, 10, 12, 15, 17, 18, 19, 20, 21, 22, 24 |
| Medium | 9 | W-03, 05, 08, 09, 11, 13, 14, 16, 23 |
| Low | 0 | |

The highest concentration is at **TB4**: five of six threats rate High. Staff accounts and pipelines bypass every customer-facing control, which is why both wallet scenarios start there.
