# Reference wallet: architecture

A fictional mobile wallet. Customers sign up with an ID check, hold a balance, send instant transfers to phone numbers and bank accounts, pay bills, and get a virtual card. The apps run in a public cloud; the ledger that holds balances runs in the company's own data center (hybrid hosting). This is one common pattern, chosen for example to keep core financial data on premises; with a cloud-hosted ledger, TB3 would change but most threats would not.

## Components

| Zone | Component | What it does |
|---|---|---|
| Customer side | Customer + wallet app | Android/iOS app on the customer's own phone |
| Cloud edge | API gateway + WAF | Single entry point for the app; rate limits, TLS termination, web application firewall |
| Cloud apps | Identity service | Login, OTP and device binding, sessions |
| | Onboarding service | Sign-up and KYC (know your customer) checks |
| | Payments service | Instant transfers: validation, limits, orchestration |
| | Cards service | Virtual card issuing and card events |
| | Bills service | Bill payments and top-ups |
| | Fraud engine | Scores logins and transactions in real time |
| | Notification service | OTPs and alerts by SMS and push |
| | Back-office portal | Used by support and operations staff |
| Cloud data | Customer database | Personal data and KYC documents |
| | Secrets manager | API keys, certificates, database credentials |
| Own data center | Core ledger | Balances and the journal of every posting |
| | Payment network connector + HSM | Connects to the national instant payment network; HSM holds signing keys |
| Build and admin plane | Workforce identity provider | Staff single sign-on with MFA |
| | Code repository + CI/CD pipeline | Builds, tests and deploys the services |
| | Container registry | Stores the images that production runs |
| Monitoring | Log pipeline + SIEM | Collects logs from every zone |
| Third parties | KYC vendor, card processor, billing aggregator, SMS/push provider | External services the wallet calls |
| External network | National instant payment network | Moves money to other banks and wallets (kept generic) |

## Data-flow diagram

```mermaid
flowchart LR
  classDef ext fill:#f2f2f2,stroke:#555,color:#111
  classDef proc fill:#e8f0fe,stroke:#1a56db,color:#111
  classDef store fill:#fff4e5,stroke:#b45309,color:#111

  CUST["Customer + wallet app"]:::ext

  subgraph TB1["TB1: Internet to cloud edge"]
    GW(["API gateway + WAF"]):::proc
  end

  subgraph CLOUD["Cloud app zone"]
    direction TB
    IDS(["Identity service"]):::proc
    ONB(["Onboarding service"]):::proc
    SVC(["Payments, cards, bills services"]):::proc
    FRD(["Fraud engine"]):::proc
    NTF(["Notification service"]):::proc
    BO(["Back-office portal"]):::proc
    CDB[("Customer database")]:::store
  end

  subgraph TB2["TB2: Third-party providers"]
    direction TB
    KYC["KYC vendor"]:::ext
    CPR["Card processor + billing aggregator"]:::ext
    SMS["SMS / push provider"]:::ext
  end

  subgraph TB3["TB3: Own data center"]
    direction TB
    LED[("Core ledger")]:::store
    CON(["Payment network connector + HSM"]):::proc
  end

  IPN["National instant payment network"]:::ext

  subgraph TB4["TB4: Build and admin plane"]
    direction TB
    STAFF["Support / ops staff"]:::ext
    WIDP(["Workforce IdP + MFA"]):::proc
    DEV["Developers"]:::ext
    CI(["Repo + CI/CD + registry"]):::proc
  end

  CUST -->|"F1"| GW
  GW -->|"F2"| IDS
  GW -->|"F3"| SVC
  GW -->|"F3"| ONB
  ONB <-->|"F4"| KYC
  SVC <-->|"F5, F6"| CPR
  NTF -->|"F7"| SMS
  SVC -->|"F8"| LED
  LED --- CON
  CON <-->|"F9"| IPN
  SVC -->|"F10"| FRD
  IDS --> NTF
  IDS --- CDB
  ONB --- CDB
  STAFF -->|"F11"| WIDP
  WIDP --> BO
  BO -->|"F11"| IDS
  DEV -->|"F12"| CI
  CI -->|"F12 deploy"| SVC
```

To keep the diagram readable, payments, cards and bills share one box, the card processor and billing aggregator share one box, and the secrets manager and log pipeline (F13) are not drawn. Every flow that crosses a zone edge crosses a trust boundary.

## Data flows

| Flow | From, to | What moves |
|---|---|---|
| F1 | Customer app to API gateway | Login, OTP, transfer requests (HTTPS) |
| F2 | Gateway to identity service | Authentication and device binding |
| F3 | Gateway to payments, onboarding, cards, bills | Business API calls |
| F4 | Onboarding to and from KYC vendor | ID images, selfie, verification result |
| F5 | Cards to and from card processor | Card issuing; authorization webhooks |
| F6 | Bills to and from billing aggregator | Bill lookups and payments |
| F7 | Notification service to SMS/push provider | OTPs and alerts |
| F8 | Payments service to core ledger | Debit and credit postings (private link) |
| F9 | Connector to and from instant payment network | Outgoing and incoming transfers |
| F10 | Payments to fraud engine | Real-time transaction scoring |
| F11 | Staff via workforce IdP to back-office | Support actions: reset device binding, change phone number, adjust limits |
| F12 | Developers to CI/CD to registry to production | Code, build artifacts, deployments |
| F13 | All zones to SIEM | Logs |

## The four trust boundaries

| Boundary | Where | Why it matters |
|---|---|---|
| **TB1** | Customer's phone to cloud edge | Everything arriving here is untrusted: real customers, bots, and attackers look the same |
| **TB2** | Cloud apps to third-party providers | The wallet depends on vendors it does not control, and shares sensitive data with them |
| **TB3** | Cloud to own data center | The ledger is the source of truth for money; anything that can post to it can create money |
| **TB4** | Build and admin plane to production | Staff and pipelines can change production directly; one stolen account here bypasses customer-side controls |

## Assumptions

- Customers authenticate with password plus OTP, and the app is bound to one device. Many wallets still send that OTP by SMS (flow F7), so this model keeps it as a realistic starting point. For institutions supervised by the CBE, EG-FinCSF v2.0 does not permit SMS OTP in digital channels (control 4.8.6.d); Part 3 treats moving away from SMS as a control.
- Staff use single sign-on with push-based MFA.
- Services run in containers; images are built by CI/CD and pulled from the registry.
- The connector signs payment messages with keys held in an HSM.
- Logs from all zones reach a central SIEM.
