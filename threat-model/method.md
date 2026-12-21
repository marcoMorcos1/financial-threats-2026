# Method

How the four threat models in this repo were built. Read this once; every model follows the same steps.

## What the models are (and are not)

- **Fictional.** None of the four systems is a real organization. They are built from generic, publicly documented patterns: a mobile wallet, a bank's mobile banking channel, a core banking environment, and a bank's internal business processes.
- **Defensive.** Attacks are described at the level a defender needs: what happens, where it shows up in logs, and where to break it. There are no exploitation steps.
- **Not exhaustive.** Each model covers four trust boundaries and the main threats at each. A real threat model would be wider and would be kept up to date as the system changes.

## Step 1: Draw the system as a data-flow diagram

Each model has one Mermaid diagram (see `architecture.md` in each folder). The shapes follow the usual data-flow diagram conventions:

| Shape | Meaning |
|---|---|
| Rectangle | External entity: a person or system outside our control |
| Rounded box | Process: software we run |
| Cylinder | Data store |
| Arrow | Data flow, numbered F1, F2... |
| Labelled box around a group | Trust zone. A **trust boundary** is where a flow crosses from one zone into another. |

Threats cluster at trust boundaries, because that is where data changes hands between parties that trust each other differently. Each model picks the four boundaries that matter most.

## Step 2: Find threats with STRIDE

At each boundary, we ask the six STRIDE questions [M01]:

| Threat | Means | The property it breaks |
|---|---|---|
| **S**poofing | Pretending to be someone or something else | Authentication |
| **T**ampering | Changing data without authorization | Integrity |
| **R**epudiation | Denying an action, with no way to prove it | Non-repudiation |
| **I**nformation disclosure | Seeing data without permission | Confidentiality |
| **D**enial of service | Overwhelming or blocking the system | Availability |
| **E**levation of privilege | Getting permissions you should not have | Authorization |

That gives six threats per boundary, 24 per model, in each `stride.md`. Every threat has an ID (W-01 for the wallet, M- for mobile banking, C- for core banking, I- for internal processes).

**Rating.** Each threat gets a likelihood and an impact (Low, Medium, High), combined into an overall rating:

| | Impact Low | Impact Medium | Impact High |
|---|---|---|---|
| **Likelihood High** | Medium | High | High |
| **Likelihood Medium** | Low | Medium | High |
| **Likelihood Low** | Low | Low | Medium |

Ratings are the author's judgment for a typical organization of this kind, informed by the evidence in Part 1. They are a starting point for discussion, not a measurement.

## Step 3: Map real threat actors to MITRE ATT&CK

Each `attack-mapping.md` links the actors from Part 1 to the ATT&CK techniques they would use against that model.

- **Version.** All technique IDs were checked against MITRE ATT&CK v20.1 (November 2026), using MITRE's official ATT&CK data [M03]. ATT&CK for Enterprise is used for servers, cloud and staff systems. ATT&CK for Mobile is used for customer phones.
- **Two kinds of evidence, kept apart:**
  - **ATT&CK documents it:** ATT&CK's own group or software page lists that technique for that actor or malware.
  - **Our mapping:** a report in `sources.md` describes the behavior in words, and we chose the matching technique. These are marked so readers know the ID is ours, not MITRE's or the report's.
- **Watch for revoked IDs.** ATT&CK changes between versions. In v20, for example, T1656 Impersonation was revoked and replaced by T1684.001, and T1562 Impair Defenses by T1685. Older guides still use the old IDs.

## Step 4: Walk attacks through the Cyber Kill Chain

Each `scenarios.md` tells one or two attacks as a story using Lockheed Martin's Cyber Kill Chain, which splits an intrusion into seven steps [M02]:

1. **Reconnaissance:** research the target
2. **Weaponization:** prepare the lure or tool
3. **Delivery:** get it to the target
4. **Exploitation:** make it run or get the victim to act
5. **Installation:** gain a foothold
6. **Command and control:** steer the attack
7. **Actions on objectives:** steal, move money, destroy

The kill chain is the story. ATT&CK is the detail inside each step. For each step, a scenario also lists **where it shows up** (the log or signal) and ends with **where to break the chain**, which feeds the controls in Part 3.

Some modern attacks skip steps. An attacker who logs in with stolen credentials installs no malware, for example. Where a step does not apply, the scenario says "not needed" and explains why, rather than forcing something in.

## Scenario list

| # | Model | Scenario |
|---|---|---|
| 1 | Wallet | Support-agent account takeover via phishing and MFA fatigue (device-code phishing as a variant) |
| 2 | Wallet | Malicious dependency in the CI/CD pipeline |
| 3 | Mobile banking | Android banking trojan performs a fraudulent transfer on the customer's device |
| 4 | Mobile banking | Automated, AI-driven attack on the banking API |
| 5 | Core banking | Stolen operator access used to send fraudulent payment messages |
| 6 | Internal processes | Vendor bank-detail change fraud |
