# Internal processes: attack scenario

One attack walked through the Cyber Kill Chain, at defensive level. See `../method.md` for the format.

---

## Scenario 6: Vendor bank-detail change fraud

**Boundary:** TB1 (outside parties to staff), then TB3 (maker-checker) and TB4 (payment execution)
**Threats:** I-01, I-02, I-13, I-18, I-24
**Actor type:** business email compromise fraudsters; no malware is used inside the bank

**In short:** a fraudster poses as a real vendor and emails the bank's accounts payable team asking to update the vendor's bank account. The change goes through without a call to the vendor's known phone number. At the next payment run, the vendor's legitimate invoice is paid into the fraudster's account. The bank usually finds out weeks later, when the real vendor asks why they have not been paid.

| Phase | What happens | ATT&CK | Where it shows up |
|---|---|---|---|
| 1. Reconnaissance | The fraudster learns who the bank's vendors are and who handles payments, from public sources or from an earlier compromise of the vendor | T1591.004, T1589.002 | Invisible to the bank |
| 2. Weaponization | The fraudster registers a domain that looks like the vendor's, or takes over a real mailbox at the vendor | T1583.001, T1586.002 | Lookalike-domain monitoring, if the bank watches its key vendors' names |
| 3. Delivery | An email arrives, often replying inside a real thread, with an official-looking letter asking to update the bank details | T1684.001, T1684.002 | **Email gateway: first-time sender domain similar to a known vendor; reply-to address that differs from the sender** |
| 4. Exploitation | The maker updates the vendor record. The checker approves without an independent call to the vendor. | (process weakness, outside ATT&CK) | **Workflow and vendor master audit log: bank-detail change, who made it, who approved it, and whether a callback was recorded** |
| 5. Installation | If the vendor's mailbox is compromised, the fraudster adds rules that hide the vendor's real replies | T1564.008 | Invisible to the bank (it happens at the vendor) |
| 6. Command and control | The fraudster keeps the email thread going, answering questions and adding urgency | T1684.001 | The same email thread; urgency and secrecy are warning signs |
| 7. Actions on objectives | The next payment run pays the real invoice into the fraudster's account, and the money is moved on quickly | T1657 | **Payment analytics: payment to bank details changed in the last few days; first payment to a new account; later, the vendor chasing an unpaid invoice** |

**Where to break the chain** (feeds Part 3):
- Verify every bank-detail change by calling the vendor on a number already on file, never one given in the request. Record the call in the workflow. *(Phase 4)*
- Show the checker exactly what changed (old and new details side by side) and require a recorded reason. *(Phase 4, I-18)*
- Hold or flag the first payment to changed bank details for a few days, and notify the vendor's previous contact of the change. *(Phase 7)*
- Monitor for lookalike domains of key vendors and of the bank itself, and enforce email authentication (SPF, DKIM, DMARC) on the bank's own domain. *(Phases 2 and 3)*
- Make sure no single person can both change payee details and release payments. *(I-13, I-24)*
