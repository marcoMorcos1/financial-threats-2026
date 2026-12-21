# Reference wallet: controls and the SOC view

Controls grouped by SDLC phase. For each one, the **SOC view** says which log shows the attack and what detection catches it. The last column lists the related control in the CBE's EG-FinCSF v2.0, for institutions in Egypt. These links are our mapping: read the control itself before relying on it.

Thresholds in the detections are starting points to tune, not standards.

| # | Phase | Control | Stops | Log source | Detection (SOC view) | EG-FinCSF v2.0 |
|---|---|---|---|---|---|---|
| W-C1 | Design | Phishing-resistant MFA (security keys or passkeys) for all staff, and number matching wherever push is still used | W-19, Scenario 1 | Workforce identity provider: sign-in and MFA logs | Five or more MFA prompts for one user in 10 minutes, then an approval; any device-code sign-in by staff who never use it | 4.1.6.e Multi-Factor Authentication |
| W-C2 | Design | Two-person approval for device resets, phone-number changes and limit increases in the back-office, with a per-agent hourly cap | W-21, W-24, Scenario 1 | Back-office audit log | One agent performing more resets than the cap; a reset followed within 30 minutes by a maximum-value transfer | 4.1.5.d IAM Standard (segregation of duties); 4.1.5.h Privileged Access Management |
| W-C3 | Design | Customer login without SMS OTP: in-app approval bound to a device-held key; step-up for new payees and large transfers | W-01, M-04 | Identity service: device binding and step-up events | New device binding followed by a new payee and a large transfer in the same session | 4.8.6.d Digital Channels Multi-Factor Authentication; 4.8.6.f Device Fingerprinting |
| W-C4 | Design | Mutual TLS and service identity between the cloud and the ledger; every posting carries an end-to-end transaction ID | W-13, W-14, W-15 | Ledger and payments service logs | Posting from a service identity that has never posted before; postings with no matching payments-service record | 4.8.6.i Encrypted Secure Communications |
| W-C5 | Code | Server-side ownership check on every object (account, card, transfer), with tests that try other users' IDs | W-04, W-06 | API gateway and application logs | One session reading records of many different customers; requests to endpoints not in the API inventory | 4.5.5.j API Management; 4.8.6.j API Gateway Security |
| W-C6 | Code | Verify signatures on every vendor webhook and callback; reject unsigned or replayed ones | W-07, W-08 | Onboarding and cards service logs | Webhook signature failures; KYC "passed" results with no matching outbound KYC request | 4.8.5.f Intersystem Integration and Connection Standard |
| W-C7 | Build | Lockfiles with exact versions; dependency updates only through reviewed pull requests; software composition analysis and secrets detection in CI; an SBOM per release | W-20, W-22, Scenario 2 | CI logs, SCA results, repository audit log | A dependency version changes in a build with no pull request that changed it; secrets detected in code or logs | 4.5.5.b Application Supply Chain Management (SBOM); 4.5.6.b CI/CD Pipeline Security |
| W-C8 | Build | No secrets during dependency install; short-lived CI credentials (workload identity); CI runners allowed to reach only the registries they need | W-22, Scenario 2 | Cloud audit log, CI runner outbound-connection logs | CI credentials used from outside the CI network; a runner connecting to a new external destination during install | 4.5.6.b CI/CD Pipeline Security; 5.2.5.e Cloud Security Privilege Management |
| W-C9 | Deploy | Sign images in the pipeline; production admits only signed images from the pipeline identity (stops images pushed from outside the pipeline; a poisoned dependency built by the pipeline is still signed, so W-C7 and W-C8 cover that) | W-23, Scenario 2 phase 7 | Container registry audit log, cluster deployment-approval logs | Image pushed by a non-pipeline identity; the cluster rejecting an unsigned image | 4.8.6.a Secure CI/CD Pipeline for Digital Channels |
| W-C10 | Run | Central logging from identity, back-office, API gateway, CI/CD, registry and ledger, kept 12 months (3 months searchable) | All | SIEM | Feeds every detection above | 3.1.5.c Centralized Log Collection; 3.1.5.d Security Logs Retention |
| W-C11 | Run | Fraud engine and SOC share alerts both ways; cooling-off period for transfers after any device reset | W-01, W-19, Scenario 1 | Fraud engine, SIEM | Fraud alert on a customer whose device was reset by an agent in the last 24 hours (cross-team correlation) | 4.8.6.b Integrated Digital Fraud Detection/Prevention |
| W-C12 | Run | Bot mitigation and rate limits per session and per account on login, OTP and sign-up | W-05, W-01 | API gateway, bot defense | Login failure ratio above normal for one source or user agent; OTP requests far above normal | 4.8.6.h Bot Mitigation |

## Detection sketches

Written as plain logic, so they can be rebuilt in any SIEM.

**MFA fatigue (W-C1, Scenario 1)**
```
FOR each user, in any 10-minute period:
  count MFA prompts that were denied or timed out
  IF count >= 5 AND the next prompt is approved
  AND the approved sign-in comes from a device or network not seen for this user in 30 days
  THEN alert (high), and check for a new MFA method registered in the next hour
```

**Dependency drift in CI (W-C7, Scenario 2)**
```
FOR each build:
  compare the resolved dependency list with the previous build on the same branch
  IF any package version changed
  AND no merged pull request in between touched the lockfile or manifest
  THEN alert (medium), and raise to high if the install step made outbound connections
```
