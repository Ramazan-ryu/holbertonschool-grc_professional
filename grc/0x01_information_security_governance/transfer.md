# transfer.md: Kessler Gears decision rights (transfer case)

**Sources:** K01 Governance Snapshot (9 February 2027), K02 Decision and Approval Log (November 2026 to January 2027), K03 Founder and Supplier Brief (11 February 2027).
**Scope note:** Kessler Gears is a 140-person, founder-led manufacturer (K01). It has no approved cybersecurity decision-rights schedule and no documented euro-denominated cyber risk acceptance threshold (K01). This file therefore sets **no monetary threshold** and does **not** import Corvant's €50,000 limit. Escalation criteria come from the founder's own words in K03: decisions that could **threaten production** or a **customer contract**, or that carry **material continuity risk** (K01).

## Design principles for a small, founder-led company

- **Proportional, not copied.** Kessler does not need Corvant's committee structure. A monthly leadership meeting (K01) plus a routine change board run by the IT lead (K03) is enough, provided authority and escalation are written down.
- **Founder decides what matters, not what is routine.** Elena Kessler keeps decisions that affect safety, customer contracts, production or material continuity (K01, K03). Standard technical changes are delegated.
- **One accountable authority per decision; separation when the requester also implements** (the IT lead's request in K03).
- **External parties do not accept Kessler's risk.** The monitoring provider supplies evidence only. It does not notify customers or accept business risk (K03). The accountant verifies costs but holds no cyber risk authority (K03).
- **Evidence limits are respected.** K02 records reported decisions, not proof of configuration (K02 footnote). An email approval is not treated as invalid unless a rule it broke is identified.

## The five issues

### Issue 1: Routine firewall changes wait for the founder (CH-41, K01)
- **Evidence:** CH-41, a routine firewall rule for the supplier quality portal, waited four working days for the founder's signature after IT had prepared a change plan and rollback (K02). The operations manager reports that the founder must sign every firewall change (K01). The founder does not want to sign routine tickets (K03).
- **Proposer (recommends):** IT lead, who prepares the change plan, rollback and risk tier.
- **Single accountable authority:** routine change board chaired by the IT lead, for changes classified as standard or routine.
- **Responsible operator (executes):** IT team member who is **not** the requester when the change is classed as high impact (K03 separation request).
- **Escalation path:** to the founder when the change could affect production, safety or a customer contract, or the change board cannot agree on its risk tier.
- **Uncertainty:** K02 does not show how "routine" is defined today. The first change board must publish the classification criteria.

### Issue 2: Persistent privileged vendor access approved by email (CH-52)
- **Evidence:** a production-line vendor asked for a **persistent privileged** remote support account, and the operations manager approved it by email. Sponsor, expiry, authorisation basis and effective privileges were not verified (K02).
- **Proposer (recommends):** the operations manager as named business sponsor, with the IT lead's assessment of the privileges actually granted.
- **Single accountable authority:** **the founder (Elena Kessler)**, because CH-52 asks for **persistent** privileged access to production-line systems, which bears directly on production continuity (K01, K03). Future time-bound, sponsored, least-privilege vendor access can be delegated to the IT lead once the schedule in Issue 5 is approved.
- **Responsible operator (executes):** IT team grants access with an expiry date and records effective privileges; the account is reviewed at expiry.
- **Escalation path:** sponsor and IT lead → founder, with the IT lead's assessment of effective privileges. The founder is the final level; any later request for standing or unrestricted vendor access always returns to her.
- **Limit:** K02 does not show whether the account was created or what it can do. The first step is to verify its effective privileges, not to assume misuse.

### Issue 3: A disruption risk "accepted" by the service owner (RSK-07)
- **Evidence:** the service owner marked a disruption risk "accepted" because the second production line launch was urgent. No formal risk acceptance mandate is recorded (K02). The company has no cyber risk acceptance threshold (K01).
- **Proposer (recommends):** the service owner, with the IT lead's assessment of impact and treatment options.
- **Single accountable authority:** **the founder**, because the risk concerns production-line disruption (material continuity risk in K01, "threaten production" in K03). Until Kessler defines its own written acceptance criteria, any risk acceptance that could affect production or a customer contract goes to her.
- **Responsible operator (executes):** the service owner applies and monitors the treatment, and the acceptance is recorded with an expiry date.
- **Escalation path:** the founder directly. If a board exists, report material acceptances to it.
- **Note:** RSK-07 is re-decided by the founder. It is not validated retroactively.

### Issue 4: Incident escalation waits for the daily production meeting (INC-13)
- **Evidence:** an incident affecting the supplier portal was reported to IT, but management and legal were told only after the daily production meeting. There is no tested classification or escalation route (K02). The outsourced monitoring provider triages alerts and supplies timestamps but does not handle legal notification (K03).
- **Proposer (recommends):** IT lead classifies the incident, using the monitoring provider's timestamps and evidence.
- **Single accountable authority (escalation and external notification):** the founder, as managing director, for any incident that could affect a customer contract or production. Legal advice is consulted on notification duties.
- **Responsible operator (executes):** IT lead opens the incident record and notifies the founder and legal **immediately on classification, without waiting for the daily meeting**. The monitoring provider supplies evidence.
- **Escalation path:** IT lead → founder and legal immediately on classification; the founder decides customer or supplier notification.
- **Limit:** K02–K03 give no contractual notice period, so this file sets no clock. The first action is for legal to confirm notice periods in the supplier portal and customer contracts, then test the route once.

### Issue 5: No cyber decision-rights schedule or risk acceptance authority (K01, K03)
- **Evidence:** no formally approved cybersecurity decision-rights schedule exists (K01). The accountant tracks spending approvals, but that spreadsheet does not define authority to accept residual cyber risk (K01), and the accountant confirms no such delegation (K03). The founder wants to know "how I will know the exceptions reached me" (K03).
- **Proposer (recommends):** IT lead drafts the schedule with the operations manager.
- **Single accountable authority:** the founder approves the schedule.
- **Responsible operator (executes):** IT lead runs the routine change board and keeps approval logs (K03). Every exception escalated to the founder is logged.
- **Escalation path:** the founder reviews the exception log at the monthly leadership meeting (K01). If a board exists, it receives a summary of material acceptances.

## Why the founder is not the approver of everything

Founder sign-off on every request is what creates Issue 1: four working days of delay on a routine, rollback-ready change (CH-41). It also hides the decisions that really matter among routine tickets. Meanwhile, risk is being accepted elsewhere without any mandate (RSK-07, CH-52), so the founder's signature on routine work does not protect the company. The proportional design delegates **routine** decisions to a logged change board and keeps **material** decisions (production, safety, customer contracts, continuity, persistent vendor privilege) with the founder. She stays in control of what matters and gains a record showing that exceptions reached her.

## First change (exactly 50 words)

First, I would publish a founder-approved decision-rights schedule that lets the IT lead's change board approve routine firewall changes like CH-41, while reserving production-threatening or contract-affecting exceptions for Elena Kessler. Requesters never self-implement high-impact changes, and every escalation reaching her is logged, so routine work stops waiting four working days. 
