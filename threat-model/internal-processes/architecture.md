# Internal processes: architecture

This model is different from the other three. It looks at a fictional bank's **business processes**, the human steps around the systems, because tricking people into using legitimate systems the wrong way needs no malware at all, and the systems' own logs record it as normal work.

## Processes in scope

| Process | What it is | Why attackers care |
|---|---|---|
| Vendor onboarding and bank-detail changes | Adding vendors and updating where their payments go | Change the bank details, and the next legitimate payment goes to the attacker |
| Payment approval (maker-checker) | One person prepares a payment or change, another approves it | If one person can do both, or the checker does not really check, there is no control |
| Help-desk password and MFA resets | Staff who are locked out get their access restored | Whoever passes the help desk's check gets the account |
| Joiner, mover, leaver | Giving, changing and removing access as people join, change roles and leave | Leftover access is unmonitored access |
| Privileged access and change management | Admins changing production systems | An admin account can change the systems that enforce every other control |

## Components

| Zone | Component | What it does |
|---|---|---|
| Outside parties | Vendors and partners | Send invoices and change requests |
| | Impersonators | Pretend to be vendors, executives or employees |
| | Email, phone and chat | How outside requests arrive |
| Staff | Maker | Prepares a payment or change request |
| | Checker | Approves it |
| | IT admins | Hold privileged access |
| Identity and help desk | Help desk | Resets passwords and MFA |
| | Identity and privileged access | Accounts, MFA, admin access |
| Maker-checker workflow | Approval workflow | Records requests and approvals |
| | Vendor master data | Vendor names and bank details |
| | Change and access requests | Tickets for system and access changes |
| Payment execution | Payment run / bank payment system | Sends the approved payments |
| Monitoring | Audit logs and SIEM | Records who did what |

## Data-flow diagram

```mermaid
flowchart LR
  classDef ext fill:#f2f2f2,stroke:#555,color:#111
  classDef proc fill:#e8f0fe,stroke:#1a56db,color:#111
  classDef store fill:#fff4e5,stroke:#b45309,color:#111

  subgraph TB1["TB1: Outside parties to staff"]
    direction TB
    VEN["Vendors and partners"]:::ext
    IMP["Impersonators"]:::ext
    CH(["Email, phone, chat"]):::proc
  end

  subgraph STAFFZ["Staff"]
    direction TB
    MAK["Maker: requests a change or payment"]:::ext
    CHK["Checker: approves"]:::ext
    ADM["IT admins"]:::ext
  end

  subgraph TB2["TB2: Identity and help desk"]
    direction TB
    HD(["Help desk: password and MFA resets"]):::proc
    IAM(["Identity + privileged access"]):::proc
  end

  subgraph TB3["TB3: Maker-checker workflow"]
    direction TB
    WF(["Approval workflow"]):::proc
    VM[("Vendor master data")]:::store
    CHG(["Change and access requests"]):::proc
  end

  subgraph TB4["TB4: Payment execution"]
    direction TB
    PAY(["Payment run / bank payment system"]):::proc
  end

  LOG[("Audit logs + SIEM")]:::store

  VEN -->|"F1 requests"| CH
  IMP -.->|"F1 lookalike requests"| CH
  CH --> MAK
  MAK -->|"F2 reset request"| HD
  HD --> IAM
  ADM -->|"F3 privileged access"| IAM
  MAK -->|"F4 submit"| WF
  CHK -->|"F4 approve"| WF
  WF -->|"F5 update"| VM
  WF --> CHG
  VM -->|"F6 payee details"| PAY
  WF -->|"F6 approved payments"| PAY
  IAM -.->|"F7"| LOG
  WF -.->|"F7"| LOG
```

## Data flows

| Flow | From, to | What moves |
|---|---|---|
| F1 | Outside parties to staff | Invoices, bank-detail change requests, calls |
| F2 | Staff to help desk | Password and MFA reset requests |
| F3 | IT admins to identity and privileged access | Admin sessions |
| F4 | Maker and checker to approval workflow | Requests and approvals |
| F5 | Workflow to vendor master data | Approved vendor changes |
| F6 | Vendor master and workflow to payment execution | Payee details and approved payments |
| F7 | Identity and workflow to audit logs | Who requested, approved and changed what |

## The four trust boundaries

| Boundary | Where | Why it matters |
|---|---|---|
| **TB1** | Outside parties to staff | Staff cannot see who is really behind an email or a call |
| **TB2** | Staff to identity and help desk | The help desk can hand an account to whoever convinces it |
| **TB3** | Maker to checker | The second person is the control. If the check is weak, skipped or done by the same person, it fails silently. |
| **TB4** | Business systems to payment execution | Once a payment leaves, recovering it is slow and often impossible |

## Assumptions

- Vendor bank-detail changes and payments above a threshold need a maker and a checker.
- The help desk verifies callers before resetting passwords or MFA.
- Approvals are recorded in a workflow tool, and its logs reach the SIEM.
