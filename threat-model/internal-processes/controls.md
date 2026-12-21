# Internal processes: controls and the SOC view

These are business processes, not software, so controls are grouped by **process stage** (request, approve, execute, reconcile) instead of SDLC phase. The SOC view stays the same. EG-FinCSF links are our mapping; read the control before relying on it.

| # | Stage | Control | Stops | Log source | Detection (SOC view) | EG-FinCSF v2.0 |
|---|---|---|---|---|---|---|
| I-C1 | Request | Lookalike-domain monitoring for the bank and its key vendors; SPF, DKIM and DMARC enforced on the bank's own domains | I-01 (lookalike-domain route only; not a hacked real vendor mailbox), Scenario 6 phases 2 and 3 | Email gateway | Mail from a newly registered domain similar to a known vendor; reply-to address that differs from the sender | 4.4.6.a Email Encryption/Authentication; 4.4.6.b Email Security Gateway |
| I-C2 | Request | Help desk verifies identity through a channel the caller does not control before any password or MFA reset | I-07, I-10 | Help-desk tickets, identity logs | MFA reset followed within an hour by sign-in from a new device or country | 4.1.5.b Identity Management Lifecycle |
| I-C3 | Approve | Every bank-detail change is verified by calling the vendor on a number already on file, and the call is recorded in the workflow | I-01, Scenario 6 | Workflow audit log | Bank-detail change approved with no callback recorded | (no direct control found) |
| I-C4 | Approve | The checker sees old and new values side by side and must enter a reason; maker and checker can never be the same person | I-13, I-15, I-18 | Workflow audit log | Same user as maker and checker; approvals within seconds of submission; one approver clearing a large share of changes | 4.1.5.d IAM Standard (segregation of duties); 4.1.6.c Identity Governance & Administration (IGA) |
| I-C5 | Approve | Access reviews at every role change and departure; no shared accounts | I-12, I-13 | Identity governance | Account active after an HR leave date; user holding both change and release rights | 4.1.6.c Identity Governance & Administration (IGA) |
| I-C6 | Execute | Hold or flag the first payment to changed bank details, and notify the vendor's previous contact of the change | I-01, Scenario 6 | Payment run, vendor master | Payment to bank details changed in the last 7 days | (no direct control found) |
| I-C7 | Execute | No single person can both add payees and release payments in the payment system | I-24 | Payment system audit log | One user adding a payee and releasing a payment to it | 4.1.5.d IAM Standard (segregation of duties) |
| I-C8 | Execute | Payment files are generated and uploaded by the system, not by hand, with an integrity check | I-20, I-22 | Payment system, file transfer logs | Payment file total or count differs from the approved batch | 4.8.5.n Data Integrity Monitoring |
| I-C9 | Reconcile | Behavior monitoring for staff with payment and vendor-master rights | I-14, I-24 | UEBA, SIEM | Vendor master changed outside the workflow (direct database or admin screen edit) | 2.6.5.e Behavioral Monitoring and Analytics; 2.6.6.a User and Entity Behavior Analytics (UEBA) |

## Detection sketch

**Payment to recently changed bank details (I-C6, Scenario 6)**
```
FOR each payment in a payment run:
  look up when the payee's bank details last changed
  IF changed in the last 7 days
  THEN hold the payment and alert (high) unless the workflow shows a recorded callback
  ALSO IF the change request came from an email domain first seen in the last 30 days
  THEN raise to critical
```
