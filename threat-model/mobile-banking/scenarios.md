# Mobile banking: attack scenarios

Two attacks walked through the Cyber Kill Chain, at defensive level. See `../method.md` for the format.

---

## Scenario 3: Android banking trojan makes a transfer on the customer's own phone

**Boundary:** TB1 (inside the phone), with impact at TB4
**Threats:** M-01, M-02, M-03, M-04, M-06, M-13
**Actor type:** Android banking trojan operators (H07, H08); techniques documented for families such as Crocodilus, GodFather and SharkBot

**In short:** a customer installs a fake app from a link in a text message. It asks for accessibility rights, which the customer grants. From then on the malware can see the screen, read OTPs, and tap inside the real banking app. It waits until the customer logs in, then makes a transfer to a mule account inside the customer's own trusted session.

| Phase | What happens | ATT&CK (Mobile) | Where it shows up |
|---|---|---|---|
| 1. Reconnaissance | The operator includes this bank's app in the malware's list of target apps | (outside ATT&CK) | Threat intel on target lists, if shared |
| 2. Weaponization | The malware is packaged as a useful-looking app (a "security update", a document reader) | T1655.001 | Invisible to the bank |
| 3. Delivery | The customer receives an SMS or chat message with a download link, outside the app store | T1660 | Phishing reports from customers; takedown services |
| 4. Exploitation | The customer installs the app and grants accessibility (and sometimes device administrator) rights | T1453, T1626.001 | **App's device signals to the fraud engine: an unknown app holds accessibility rights** |
| 5. Installation | The malware hides its icon and keeps running in the background | T1628.001 | Device signals (if the app checks for them) |
| 6. Command and control | The malware reports to its server over normal web traffic and waits for instructions | T1437.001 | Invisible to the bank |
| 7. Actions on objectives | When the customer opens the banking app, the malware captures credentials with an overlay, reads the OTP, and injects taps to add a payee and send money. Some families also allow remote control of the phone. | T1417.002, T1636.004, T1516, T1663 | **Fraud engine: new payee plus high-value transfer in the same session; input that is too fast or too regular for a human; accessibility or screen-sharing active during the transfer** |

**Where to break the chain** (feeds Part 3):
- In the app, detect when accessibility services or screen sharing are active during sensitive actions, and send that signal to the fraud engine. *(Phases 4 and 7)*
- Block overlays on the app's sensitive screens and protect them from screen capture. *(Phase 7)*
- Move OTPs away from SMS, toward in-app approval bound to the device key. For CBE-supervised institutions this is already required: EG-FinCSF v2.0 control 4.8.6.d does not permit SMS OTP in digital channels. *(Phase 7)*
- Treat "new payee then large transfer" as high risk: add a cooling-off period or out-of-band confirmation. *(Phase 7)*
- Warn customers clearly and repeatedly: the bank never asks them to install apps from links. *(Phase 3)*

---

## Scenario 4: Automated, AI-driven attack on the banking API

**Boundary:** TB2 (phone to bank edge), with impact at TB4
**Threats:** M-07, M-10, M-11, M-12
**Actor type:** financially motivated crews using autonomous attack frameworks such as ARTEX (C01, C01c, C02)

**In short:** an attacker points an autonomous attack framework at the bank's mobile API with a goal ("find customer data, find a way to move money"). The agent maps the API, tests it for known classes of flaw, and finds an endpoint that returns account data for any account ID. It collects data automatically. The whole run takes hours, not weeks (C01).

| Phase | What happens | ATT&CK (Enterprise) | Where it shows up |
|---|---|---|---|
| 1. Reconnaissance | The agent maps the API from the public app and its traffic, and finds older or undocumented endpoints | T1595.002 | **API gateway: one client calling many endpoints it has never used, including ones the current app does not call** |
| 2. Weaponization | The agent chains known flaw classes (missing authentication, broken object-level authorization) into tests | (our mapping, C01c) | Invisible |
| 3. Delivery | Test requests are sent at high volume, sometimes through many IP addresses | T1190 | **WAF and gateway: bursts of 401, 403 and 404 responses; unusual user agents; request rates beyond any human** |
| 4. Exploitation | One endpoint returns data for any account ID because it checks the login, not the owner | T1190 | **Backend: one session reading many different customers' accounts; sequential IDs** |
| 5. Installation | Not needed. Nothing is installed; the flaw is used directly through the API. | n/a | n/a |
| 6. Command and control | Not needed in the classic sense. The agent's own framework steers the next request based on the last response. | n/a | n/a |
| 7. Actions on objectives | Customer data is collected and sent out automatically, and used for fraud or extortion | T1119, T1020 | **Data loss and API analytics: response volume per session far above normal** |

**Where to break the chain** (feeds Part 3):
- Check object ownership on every request, server side, with tests that try other users' IDs. *(Phase 4, M-10)*
- Keep an inventory of API endpoints and retire old ones; anything not in the inventory is blocked at the gateway. *(Phase 1, M-12)*
- Rate-limit per session and per account, not only per IP address. *(Phases 3 and 7)*
- Alert when one session touches many customers' records. This works whether the attacker is a human, a script or an AI agent. *(Phase 4)*
