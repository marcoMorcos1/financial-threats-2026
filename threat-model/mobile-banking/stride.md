# Mobile banking: STRIDE threats

Six threats at each of the four trust boundaries in `architecture.md`. Ratings use the matrix in `../method.md`.

## TB1: Inside the customer's phone

| ID | STRIDE | Threat | Element | Likelihood / Impact | Rating | Link |
|---|---|---|---|---|---|---|
| M-01 | Spoofing | Malware draws a fake login screen over the real app (an overlay) and captures the customer's credentials | F2, app | H / H | **High** | H07, H08 |
| M-02 | Tampering | Malware abuses accessibility features to tap and type inside the real app, creating a transfer the customer never made | F2, app | H / H | **High** | H08, Scenario 3 |
| M-03 | Repudiation | Fraud done on the customer's own phone, in their own session, looks exactly like the customer. Neither side can easily prove who acted. | App, backend logs | H / M | **High** | H08 |
| M-04 | Information disclosure | Malware reads OTPs from SMS or notifications, or captures the screen | F2, F7 | H / H | **High** | H07, H08 |
| M-05 | Denial of service | Malware locks the phone or files and demands payment, or blocks the banking app | Phone | M / M | Medium | H08 (extortion features) |
| M-06 | Elevation of privilege | Malware tricks the customer into granting accessibility or device administrator rights, gaining near-full control of the phone | Phone OS | H / H | **High** | H07 |

## TB2: Phone to bank edge

| ID | STRIDE | Threat | Element | Likelihood / Impact | Rating | Link |
|---|---|---|---|---|---|---|
| M-07 | Spoofing | Scripts or automated agents log in with leaked password lists (credential stuffing) | F3, auth server | H / H | **High** | C01, C03 |
| M-08 | Tampering | A repackaged or hooked app changes requests, for example removing a client-side limit check | F3 | M / H | **High** | |
| M-09 | Repudiation | API requests carry no signature or nonce, so a replayed request cannot be told apart from a real one | F3, backend | M / M | Medium | |
| M-10 | Information disclosure | The API returns accounts or transactions of other customers because object ownership is not checked | F4, backend | H / H | **High** | C01c, Scenario 4 |
| M-11 | Denial of service | Automated traffic scrapes or floods the API faster than rate limits were designed for | API gateway | M / M | Medium | C01 |
| M-12 | Elevation of privilege | An endpoint has no authentication, or an access token grants wider scope than the app needs | F4, auth server | M / H | **High** | C01c, Scenario 4 |

## TB3: Bank to third parties

| ID | STRIDE | Threat | Element | Likelihood / Impact | Rating | Link |
|---|---|---|---|---|---|---|
| M-13 | Spoofing | Attackers send SMS messages that look like they come from the bank, with a link to a fake app or login page | F7, customer | H / M | **High** | H07 |
| M-14 | Tampering | A compromised third-party SDK ships malicious code inside the bank's own app | F1, SDKs | L / H | Medium | H03 |
| M-15 | Repudiation | The bank cannot tell what data an SDK collected or sent, because SDK traffic is not inventoried | F6 | M / M | Medium | |
| M-16 | Information disclosure | An analytics SDK collects screen content or personal data and sends it to its vendor | F6, SDK vendor | M / H | **High** | |
| M-17 | Denial of service | The SMS provider fails and customers cannot receive OTPs | F7 | M / M | Medium | |
| M-18 | Elevation of privilege | SDK code runs with all of the app's permissions, so a flaw in the SDK is a flaw in the bank's app | App | L / H | Medium | |

## TB4: Mobile backend to core banking

| ID | STRIDE | Threat | Element | Likelihood / Impact | Rating | Link |
|---|---|---|---|---|---|---|
| M-19 | Spoofing | Something other than the mobile backend calls the integration layer using a shared, static credential | F8 | L / H | Medium | |
| M-20 | Tampering | Transfer details are changed between the mobile backend and the core | F8 | L / H | Medium | A03 |
| M-21 | Repudiation | A transfer cannot be traced end to end because the mobile and core systems use different IDs | F8 | M / M | Medium | |
| M-22 | Information disclosure | The core returns far more data than the app shows, and the API passes it all through | F8, F4 | M / H | **High** | |
| M-23 | Denial of service | Core banking maintenance or end-of-day processing makes the app unavailable at peak times | Integration layer | M / M | Medium | |
| M-24 | Elevation of privilege | The mobile backend's service account can call admin or bulk functions in the core | Integration layer | M / H | **High** | |

## Summary

| Rating | Count | IDs |
|---|---|---|
| High | 13 | M-01, 02, 03, 04, 06, 07, 08, 10, 12, 13, 16, 22, 24 |
| Medium | 11 | M-05, 09, 11, 14, 15, 17, 18, 19, 20, 21, 23 |
| Low | 0 | |

TB1 is the boundary banks control least: five of six threats there rate High, and the attacker is already inside the customer's trusted device. That is why detection for Scenario 3 has to rely on device and behavior signals rather than credentials.
