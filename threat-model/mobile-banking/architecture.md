# Mobile banking: architecture

A fictional bank's mobile banking channel. Customers log in on their own phones, see balances, and send transfers. The app talks to a mobile backend, which talks to the core banking system through an integration layer. This model focuses on the channel; the core banking side has its own model in `../core-banking/`.

## Components

| Zone | Component | What it does |
|---|---|---|
| Customer's phone | Customer | Uses the app; receives OTPs and alerts |
| | Other apps | Everything else installed on the phone, which may include malware |
| | Mobile banking app + embedded SDKs | The bank's app, plus third-party code inside it (analytics, device risk) |
| | On-device keystore | Holds the device-binding key created at registration |
| External | App stores | Where customers should get the app |
| Bank edge | API gateway + WAF + bot defense | Single entry point; rate limits, request inspection, bot detection |
| Bank mobile backend | Auth server + device registration | Login (OAuth 2.0 / OpenID Connect), MFA, device binding |
| | Mobile backend API | Business logic for the app: accounts, payees, transfers |
| | Fraud + device-risk engine | Scores sessions and transactions using device and behavior signals |
| | Notification service | OTPs and alerts |
| Third parties | SDK vendors | Receive telemetry from the SDKs inside the app |
| | SMS / push provider | Delivers OTPs and alerts |
| Core banking integration | Integration layer | The only path from the mobile backend into core banking |
| | Core banking system | Accounts and balances (see the core banking model) |

## Data-flow diagram

```mermaid
flowchart LR
  classDef ext fill:#f2f2f2,stroke:#555,color:#111
  classDef proc fill:#e8f0fe,stroke:#1a56db,color:#111
  classDef store fill:#fff4e5,stroke:#b45309,color:#111

  subgraph TB1["TB1: Customer's phone (OS and other apps)"]
    direction TB
    CUST["Customer"]:::ext
    OTH["Other apps, incl. possible malware"]:::ext
    APP(["Mobile banking app + embedded SDKs"]):::proc
    KS[("On-device keystore")]:::store
  end

  STORE["App stores"]:::ext

  subgraph TB2["TB2: Internet to bank edge"]
    direction TB
    GW(["API gateway + WAF + bot defense"]):::proc
  end

  subgraph BANK["Bank mobile backend"]
    direction TB
    AUTH(["Auth server + device registration"]):::proc
    BFF(["Mobile backend API"]):::proc
    RISK(["Fraud + device-risk engine"]):::proc
    NTF(["Notification service"]):::proc
  end

  subgraph TB3["TB3: Third parties"]
    direction TB
    SDKV["SDK vendors: analytics, device risk"]:::ext
    SMS["SMS / push provider"]:::ext
  end

  subgraph TB4["TB4: Core banking integration"]
    direction TB
    INT(["Integration layer"]):::proc
    CORE[("Core banking system")]:::store
  end

  STORE -->|"F1 install"| APP
  CUST --> APP
  OTH -.->|"F2 overlays, accessibility"| APP
  APP --- KS
  APP -->|"F3 login, payments"| GW
  GW -->|"F4"| AUTH
  GW -->|"F4"| BFF
  BFF -->|"F5 scoring"| RISK
  APP -->|"F6 telemetry"| SDKV
  NTF -->|"F7 OTP, alerts"| SMS
  SMS -->|"F7"| CUST
  BFF -->|"F8 transfers, balances"| INT
  INT --- CORE
```

## Data flows

| Flow | From, to | What moves |
|---|---|---|
| F1 | App store to phone | App installation and updates |
| F2 | Other apps to banking app (unwanted) | Screen overlays, accessibility events, injected taps: the malware path |
| F3 | App to API gateway | Login, MFA, payee and transfer requests (HTTPS) |
| F4 | Gateway to auth server and mobile backend | Authentication, then business API calls |
| F5 | Mobile backend to fraud engine | Session and transaction scoring |
| F6 | App SDKs to SDK vendors | Analytics and device telemetry |
| F7 | Notification service to SMS/push provider to customer | OTPs and alerts |
| F8 | Mobile backend to integration layer to core | Balance queries, transfers |

## The four trust boundaries

| Boundary | Where | Why it matters |
|---|---|---|
| **TB1** | Inside the customer's phone: other apps and the OS versus the banking app | The bank does not control the device. Malware on the same phone can see and touch what the customer sees and touches. |
| **TB2** | Phone to bank edge | Requests from the real app, a modified app, a script and an AI agent all arrive here |
| **TB3** | Bank to third parties | SDK code runs inside the app with the app's permissions; SMS delivery is outside the bank's control |
| **TB4** | Mobile backend to core banking | Anything the mobile backend can ask the core to do, an attacker who controls the backend can ask too |

## Assumptions

- The app binds to one device at registration using a key in the device keystore.
- Login uses password plus an OTP or in-app approval; high-value transfers need step-up authentication.
- The fraud engine receives device signals from the app (for example, whether accessibility services or screen sharing are active).
- Android and iOS are both supported. The malware threats at TB1 apply mostly to Android, where malware spread outside app stores and accessibility abuse are documented (H07, A08).
