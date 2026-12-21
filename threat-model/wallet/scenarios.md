# Reference wallet: attack scenarios

Two attacks walked through the Cyber Kill Chain. Described at the level a defender needs: what happens, where it shows up, and where to break it. See `../method.md` for the format.

---

## Scenario 1: Support-agent account takeover via phishing and MFA fatigue

**Boundary:** TB4 (admin plane), with impact at TB1 and TB3
**Threats:** W-19, W-21, W-24
**Actor type:** financially motivated crew using Scattered Spider-style tradecraft (A07); the people door from Part 1 (C03)

**In short:** an attacker phishes a support agent's password, spams them with MFA prompts until they approve one, and then uses the back-office portal to reset customers' device bindings. With the customers' accounts now tied to the attacker's phone, the attacker drains their balances through instant transfers.

| Phase | What happens | ATT&CK | Where it shows up |
|---|---|---|---|
| 1. Reconnaissance | The attacker finds support staff names and roles on LinkedIn and the company website | T1589.003, T1591.004, T1593.001 | Mostly invisible. Threat intel on lookalike domains may catch the next step. |
| 2. Weaponization | The attacker registers a lookalike domain and builds a fake single sign-on page | T1583.001, T1608.005 | Email security: newly registered lookalike domains |
| 3. Delivery | The agent receives a message or a call ("IT here, your account needs re-verification") with the link | T1598.003, T1598.004, T1684.001 (posing as IT) | Email gateway logs; help-desk call records |
| 4. Exploitation | The agent enters their password. The attacker logs in and triggers MFA push after push until the agent taps "approve" | T1621, T1078.004 | **Identity provider logs: many MFA prompts for one user in minutes, then one approval, from a new device or network** |
| 5. Installation | The attacker registers their own MFA device on the account so they no longer need the agent | T1098.005 | Identity provider audit log: new MFA method added right after the suspicious approval |
| 6. Command and control | Not needed. The attacker uses the normal back-office portal in a browser, as the agent | T1078.004 (using the hijacked account) | Back-office logs: agent session from an unusual location or device |
| 7. Actions on objectives | The attacker resets device bindings and phone numbers for several customers, then moves their balances out through instant transfers | T1657 | **Back-office audit log: many device resets by one agent in a short time; fraud engine: new device followed by maximum transfers to new payees** |

**Where to break the chain** (feeds Part 3):
- Use phishing-resistant MFA for staff (security keys or passkeys), or at least number matching, so prompt spam stops working. *(Phase 4)*
- Alert on a burst of MFA prompts followed by an approval, and on a new MFA method registered soon after. *(Phases 4 and 5)*
- Require a second person to approve device resets and phone-number changes, and cap how many one agent can do per hour. *(Phase 7, W-24)*
- After any device reset, hold outgoing transfers for a cooling-off period and notify the customer on their old channel. *(Phase 7)*

**Variant: device-code phishing.** Same goal, different route. Instead of spamming prompts, the attacker sends the agent a real sign-in page that asks them to enter a short code. The agent completes their normal sign-in, MFA included, on the real page, and that sign-in is handed to the attacker's device, so MFA does not help (H06). In ATT&CK terms the phishing is T1566.002, the resulting token is stolen (T1528), and the attacker then uses it (T1550.001). It shows up in identity provider logs as a device-code sign-in, which most staff never need. Blocking the device-code flow for accounts that do not need it removes this route.

---

## Scenario 2: Malicious dependency in the CI/CD pipeline

**Boundary:** TB4 (build plane), with impact everywhere the build is deployed
**Threats:** W-20, W-22, W-23
**Actor type:** supply chain attackers (H03, H04); ATT&CK documents APT38 using compromised dependencies (T1195.001) and poisoned pipeline execution (T1677) (A03)

**In short:** an attacker publishes a malicious version of a popular open source package. The wallet's build pulls it in automatically. The package's install script runs inside the CI/CD runner, steals the pipeline's secrets, and the attacker uses those secrets to push a backdoored image into production.

| Phase | What happens | ATT&CK | Where it shows up |
|---|---|---|---|
| 1. Reconnaissance | The attacker picks widely used packages, not this wallet specifically. Public dependency files make it easy to see who uses what. | T1593.003 Search Open Websites/Domains: Code Repositories | Invisible to the wallet |
| 2. Weaponization | The attacker takes over a package maintainer's account (or publishes a lookalike name) and adds a malicious install script | T1195.001 | Visible only to the registry and the security community; advisories usually follow within days |
| 3. Delivery | The wallet's build accepts version ranges, so the next build installs the new malicious version | T1195.001 | **CI logs and lockfile diff: a dependency changed version without a pull request that changed it** |
| 4. Exploitation | The install script runs inside the CI runner with the runner's permissions | T1059.007 | **CI runner: unexpected network connections or processes during the install step** |
| 5. Installation | The script collects deploy keys and tokens from environment variables and files | T1552.001, T1552.004 | Secrets manager and cloud audit logs: pipeline credentials used from outside the CI network |
| 6. Command and control | Stolen secrets are sent out over normal HTTPS, often to a legitimate web service | T1567 | Outbound-connection logs from CI runners (runners should talk to very few destinations) |
| 7. Actions on objectives | The attacker uses the stolen deploy key to push a backdoored image, which production then runs. In worm-like campaigns, stolen publishing tokens are also used to infect more packages (H04) | T1525, T1195.001 | **Container registry audit log: an image pushed by a credential, from a place, or at a time that does not match the pipeline** |

**Where to break the chain** (feeds Part 3):
- Pin exact dependency versions with a lockfile, and update them through reviewed pull requests. *(Phase 3)*
- Disable install scripts in CI where possible, and run builds with no secrets in the install step. *(Phase 4)*
- Use short-lived, narrowly scoped credentials for CI (for example, workload identity) instead of long-lived deploy keys. *(Phase 5)*
- Let CI runners connect out only to the registries and services they need. *(Phase 6)*
- Sign images in the pipeline and let production run only signed images. *(Phase 7)*
