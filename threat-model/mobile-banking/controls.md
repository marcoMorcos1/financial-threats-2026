# Mobile banking: controls and the SOC view

Same format as the wallet. EG-FinCSF links are our mapping; read the control before relying on it. Thresholds are starting points to tune.

| # | Phase | Control | Stops | Log source | Detection (SOC view) | EG-FinCSF v2.0 |
|---|---|---|---|---|---|---|
| M-C1 | Design | No SMS OTP for customer authentication; use in-app approval bound to a device-held key, with step-up for high-risk actions | M-04, Scenario 3 | Auth server, device registration | Step-up approved from a device whose binding changed in the last 24 hours | 4.8.6.d Digital Channels Multi-Factor Authentication; 4.8.6.f Device Fingerprinting |
| M-C2 | Design | Treat "new payee then large transfer" as high risk: cooling-off period or out-of-band confirmation | M-02, M-03, Scenario 3 | Mobile backend, fraud engine | New payee and a transfer above the customer's normal range within one session | 4.8.6.b Integrated Digital Fraud Detection/Prevention |
| M-C3 | Code | In-app runtime protection: detect tampering, repackaging, hooking and emulators; block overlays and screen capture on sensitive screens | M-01, M-08, Scenario 3 | App telemetry to fraud engine | Session from a repackaged or hooked app; overlay attempt reported on a login or transfer screen | 4.8.6.n Runtime Application Self Protection (RASP) |
| M-C4 | Code | App reports whether accessibility services, screen sharing or remote-access apps are active during sensitive actions | M-02, M-06, Scenario 3 | App telemetry to fraud engine | Accessibility service or screen sharing active while a transfer is confirmed; input timing too fast or regular for a person | 4.8.6.g Device Intelligence Platform (DIP) |
| M-C5 | Code | Server-side ownership checks on every object; an inventory of every API endpoint, with anything outside it blocked at the gateway | M-10, M-12, Scenario 4 | API gateway, backend logs | One session reading many customers' accounts; calls to endpoints the current app never uses | 4.5.5.j API Management; 4.8.6.j API Gateway Security |
| M-C6 | Code | Request signing and nonces for high-risk API calls | M-09 | Backend logs | Replayed nonce; signature failures from one device | 4.8.5.e Web and API Security |
| M-C7 | Build | Inventory every third-party SDK in the app; review what data each one collects; keep an SBOM per release | M-14, M-15, M-16 | Build pipeline, SBOM | New SDK or SDK version in a release without a review record | 4.5.5.b Application Supply Chain Management (SBOM) |
| M-C8 | Deploy | Signed release pipeline for the app and backend; warn customers that the bank never asks them to install apps from links | Reduces M-13 | Release pipeline, customer phishing reports | Spike in customer reports of fake bank SMS or apps | 4.8.6.a Secure CI/CD Pipeline for Digital Channels; 4.8.5.d Customer Security Awareness |
| M-C9 | Run | Bot mitigation and rate limits per session and per account, not only per IP address | M-07, M-11, Scenario 4 | API gateway, bot defense | Bursts of 401/403/404 responses; request rates beyond any human; credential-stuffing patterns | 4.8.6.h Bot Mitigation |
| M-C10 | Run | Least-privilege service account for the mobile backend into the core; no admin or bulk functions | M-22, M-24 | Integration layer logs | Mobile backend calling a core function outside its allowed list | 4.1.5.i Shared, Service, and Local Accounts Management |
| M-C11 | Run | Fraud, SOC and call center share alerts and case handling | M-03, Scenario 3 | Fraud engine, SIEM, case management | Customer complaint of an unknown transfer matched to a session with device-risk signals | 4.8.6.b Integrated Digital Fraud Detection/Prevention; 4.8.5.c Cyber-Enabled Fraud Collaboration |

## Detection sketches

**One session, many customers (M-C5, Scenario 4)**
```
FOR each authenticated session, in any 15-minute period:
  count the distinct owners of the objects the session asked for by ID (accounts, cards, transfers)
  DO NOT count payee-name lookups or counterparties shown in transaction history: those normally belong to other customers
  EXCLUDE business profiles that are authorized to manage several customers
  IF the session requested, by ID, any object that its own customer does not own or co-own
  THEN alert (high); include request rate, user agent and endpoints called
```

**On-device fraud signal (M-C4, Scenario 3)**
```
FOR each transfer confirmation:
  IF the app reported an active accessibility service not on the allow list
     OR screen sharing / remote access active
  AND (the payee is new OR the amount is above the customer's 90-day maximum)
  THEN hold the transfer and alert fraud (high); open a SOC case if several customers show the same app
```
