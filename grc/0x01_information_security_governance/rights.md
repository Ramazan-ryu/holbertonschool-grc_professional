# rights.md: Corvant Logistics Decision-Rights Catalogue (D01 to D12)

**Owner:** GRC Lead, for Nadia Hartmann, Head of Information Security
**Authority for this model:** board mandate of 20 November 2026 (security governance to be made clear by end of Q1 2027); model approved by the CEO (Marten Vos) under that mandate; committee powers defined in `charter.md` for Board adoption in March 2027.
**Applied-state statement:** this file is a proposed policy. I claim that the live directory and Service Desk reflect it **only because all three required proofs exist**: (1) portal approval: RFC-P2-0002 approved by the CEO in the Service Desk workflow; (2) post-implementation check: RFC-P2-0002 status APPLIED with post-implementation check passed and four rule tests as expected; (3) lab state flag: Check my lab "State: rights applied: passed" (`3-flags.txt`). Without any one of these, the policy would be reported as proposed, not applied. Nothing was changed directly in AD, database rows or approval tables. Details are in Part C.
**Scope:** exactly the twelve decisions supplied in `data/decision_rights_catalogue.csv` (P2 pack) and listed in the Service Desk change form "Apply rights.md". No decision has been added, merged or renamed.

Each decision below has **one** accountable authority, a **proposer**, a separate **operational executor**, consulted roles, an approval threshold, a required record, an escalation route, the **authority basis** (board mandate, charter section or delegation) and **traceable live evidence** (RFC or EVR ID). A job title on its own is never treated as authorisation.


## Allocation summary (one accountable authority per decision)

Where the accountable authority is a body (Board, Change board, Security steering group), it decides as **one body by a recorded decision under its chair**, never as several individuals. Body names are the role options in the Service Desk change form.

| ID | Decision (as supplied) | Accountable (exactly one) | Proposer | Operational executor |
|---|---|---|---|---|
| D01 | Approve annual information security strategy | Board of Directors (one resolution) | CEO (Marten Vos), presenting the Head of IS draft | Head of Information Security (Nadia Hartmann) |
| D02 | Approve exceptions to customer security schedule | General Counsel (Ana Ferreira) | Customer account owner requesting the exception | Head of Information Security (Nadia Hartmann) |
| D03 | Accept risk exposure above €50,000 | CEO (Marten Vos) | Head of Information Security (Nadia Hartmann) | Business risk owner |
| D04 | Accept risk exposure up to €50,000 | Operations manager (under current written delegation) | Head of Information Security (Nadia Hartmann) | Business risk owner |
| D05 | Authorize emergency high-risk production change | Change board (one recorded decision; requester excluded) | Change requester | IT Director (Paolo Ricci) |
| D06 | Stop a production release with open critical security finding | Head of Information Security (Nadia Hartmann) | Release manager | IT Director (Paolo Ricci) |
| D07 | Approve routine patch deployment | IT Director (Paolo Ricci) | Vulnerability management owner | IT operations engineer |
| D08 | Approve supplier privileged access renewal | Head of Information Security (Nadia Hartmann) | Named Corvant contract sponsor | IT Director (Paolo Ricci) |
| D09 | Trigger notification for customer-data incident | Head of Information Security (Nadia Hartmann) | Service Desk incident manager | Service desk manager |
| D10 | Set quarterly risk reporting direction | Security steering group (one quorate decision, chaired by the CEO) | Head of Information Security (Nadia Hartmann) | CEO (Marten Vos) |
| D11 | Approve staffing implementation within agreed budget | Head of Information Security (Nadia Hartmann) | Security team lead | HR hiring owner |
| D12 | Escalate unresolved security-control disagreement | CEO (Marten Vos) | Objecting executive | Executive named in the CEO decision |

For all twelve decisions the accountable authority, the proposer and the operational executor are three different roles. No role approves its own proposal, and no executor approves its own work.

---

## Part A. Catalogue

### D01 · Approve annual information security strategy
- **Accountable (one):** Board of Directors
- **Proposer:** CEO (Marten Vos), presenting the strategy drafted by the Head of Information Security
- **Operational executor:** Head of Information Security (Nadia Hartmann), who executes the approved strategy
- **Consulted:** CEO, CFO, COO, General Counsel, IT Director
- **Approval threshold:** once a year, and on any material change; Board resolution
- **Required record:** Board minute citing the approved strategy version
- **Escalation route:** none above the Board
- **Authority basis:** board mandate 20 Nov 2026; `charter.md` s.3 reserves strategy approval to the Board; board resolution P2-D06 (20 Nov 2026) requests a Security Governance Charter with decision rights by the March 2027 board; P2-D03 (board retains oversight of enterprise risk appetite)
- **Traceable live evidence:** RFC-P2-0002 post-implementation result DR-D01-Accountable = Role-Board; no live event exists yet for this decision; the record above is what each decision must leave
- **Why:** setting direction is a governance act; management drafts and executes but cannot approve its own strategy

### D02 · Approve exceptions to customer security schedule
- **Accountable (one):** General Counsel
- **Proposer:** customer account owner who needs the exception
- **Operational executor:** Head of Information Security (Nadia Hartmann), who operates the compensating controls
- **Consulted:** CEO, COO, Head of Information Security
- **Approval threshold:** any deviation from a contractual customer security schedule (for example Halden)
- **Required record:** exception register entry with expiry date and customer impact
- **Escalation route:** CEO when the exception is material or the customer must be told
- **Authority basis:** board mandate; `charter.md` s.3 and s.7 (exception register); P2-D03 (board retains oversight of material customer commitments; no binding contractual duty may be waived by a manager); JD05 (General Counsel interprets customer notification contracts); P2-D09 (Halden schedule)
- **Traceable live evidence:** RFC-P2-0002 post-implementation result DR-D02-Accountable = Role-GeneralCounsel; no live event exists yet for this decision; the record above is what each decision must leave
- **Why:** a deviation from a customer contract is a legal commitment; the security function proposes because it owns the controls, but cannot approve its own exception

### D03 · Accept risk exposure above €50,000
- **Accountable (one):** CEO
- **Proposer:** Head of Information Security (Nadia Hartmann), who assesses the risk and recommends treatment
- **Operational executor:** business risk owner, who applies and monitors the treatment
- **Consulted:** CFO, General Counsel, business risk owner
- **Approval threshold:** any exposure above €50,000, or any acceptance relying on an expired delegation
- **Required record:** risk register acceptance with amount, rationale, expiry and approver
- **Escalation route:** Board of Directors when the exposure exceeds the Board's risk appetite
- **Authority basis:** board mandate; `charter.md` s.3 and s.10; €50,000 delegation limit loaded as a Service Desk rule by RFC-P2-0002; P2-D03 delegation schedule v2026-09 (above EUR 50,000 requires an appropriately authorized executive decision); P2-D06 (no manager-only acceptance of high material risks); JD01 (CEO accountable for risk decisions delegated by the board)
- **Traceable live evidence:** RFC-P2-0002 post-implementation result DR-D03-Accountable = Role-CEO; rule test in RFC-P2-0002: EUR 420,000 accepted by an operations manager = blocked
- **Why:** the €180,000 exposure was accepted by an operations manager "without CEO referral" (mail of 22 Sep 2026) and the €420,000 exposure by a regional operations manager with "no board escalation" (mail of 16 Oct 2026), both above the P2-D03 ceiling (`gaps.csv` GAP-06, GAP-07). The CFO is consulted so that financial authority stays visible.

### D04 · Accept risk exposure up to €50,000
- **Accountable (one):** Operations manager
- **Proposer:** Head of Information Security (Nadia Hartmann), who assesses the risk
- **Operational executor:** business risk owner, who applies and monitors the treatment
- **Consulted:** IT Director, business risk owner
- **Approval threshold:** exposure of €50,000 or less, and only under a current written delegation
- **Required record:** risk register acceptance with expiry
- **Escalation route:** D03 (CEO) if the delegation has expired or the amount is uncertain
- **Authority basis:** written delegation limited to €50,000 by this model; `charter.md` s.3 (left with management, reported to the Group); P2-D03 (operational managers may accept up to EUR 50,000 provided no binding contractual duty is waived)
- **Traceable live evidence:** RFC-P2-0002 post-implementation result DR-D04-Accountable = Role-OperationsManager; rule test in RFC-P2-0002: EUR 40,000 accepted by an operations manager = allowed
- **Why:** low-value acceptance is a management decision that needs speed, but an expired delegation can never be used

### D05 · Authorize emergency high-risk production change
- **Accountable (one):** Change board (emergency session)
- **Proposer:** change requester
- **Operational executor:** IT Director (Paolo Ricci), through IT operations
- **Consulted:** Head of Information Security, service owner
- **Approval threshold:** every high-risk or emergency change. The requester can never approve. Emergency changes may be approved retrospectively only by a different approver within the procedure window.
- **Required record:** change record with approver, approval timestamp and change board decision
- **Escalation route:** CEO if the change board cannot convene in time
- **Authority basis:** board mandate; `charter.md` s.3 and s.10; P2-D01 policy s.4 (requester may not be sole final approver); P2-D03 (independent change-board approval except documented retrospective emergency procedure)
- **Traceable live evidence:** RFC-P2-0002 post-implementation result DR-D05-Accountable = Role-ChangeBoard; rule tests in RFC-P2-0002: self-approved high-risk change without change board = blocked, with change board = allowed; baseline evidence EVR-P2-0003 and EVR-P2-0004
- **Why:** `EVR-P2-0003` and walkthrough `EVR-P2-0004` show CHG-2026-118 and CHG-2026-144 approved by their own requesters with no change board decision (`gaps.csv` GAP-04, GAP-05). CHG-2026-088 shows the permitted emergency pattern (EXC-02).

### D06 · Stop a production release with open critical security finding
- **Accountable (one):** Head of Information Security
- **Proposer:** release manager or security testing (reports the finding)
- **Operational executor:** IT Director (Paolo Ricci), who halts the deployment
- **Consulted:** COO, IT Director
- **Approval threshold:** any open critical finding at the release gate
- **Required record:** release-stop record with finding ID, decision time and decision-maker
- **Escalation route:** CEO under D12; the CEO alone may override, and only by recording a D03 risk acceptance
- **Authority basis:** board mandate; `charter.md` s.9 (objection route); P2-D11 (REL-2026-044 shipped because no role was empowered to stop it); P2-D02 (no charter resolves release-gate disputes); JD02 (Head of IS establishes security requirements)
- **Traceable live evidence:** RFC-P2-0002 post-implementation result DR-D06-Accountable = Role-HeadOfIS; no live event exists yet for this decision; the record above is what each decision must leave
- **Why:** REL-2026-044 shipped on 19 Dec 2026 with a critical finding open because no role could stop it (P2-D11; `gaps.csv` GAP-10). One named authority is needed, independent of delivery pressure.

### D07 · Approve routine patch deployment
- **Accountable (one):** IT Director
- **Proposer:** vulnerability management owner
- **Operational executor:** IT operations engineer
- **Consulted:** service owner
- **Approval threshold:** pre-approved standard changes only
- **Required record:** standard change record
- **Escalation route:** change board (D05) if the patch is reclassified as high risk
- **Authority basis:** delegation to the IT Director for pre-approved standard changes; `charter.md` s.3; JD03 (IT Director owns technical implementation subject to approval controls)
- **Traceable live evidence:** RFC-P2-0002 post-implementation result DR-D07-Accountable = Role-ITDirector; baseline evidence EVR-P2-0003 (131 standard changes)
- **Why:** routine patching is management, not governance; 131 of the 150 changes in `EVR-P2-0003` are standard

### D08 · Approve supplier privileged access renewal
- **Accountable (one):** Head of Information Security
- **Proposer:** named Corvant contract sponsor
- **Operational executor:** IT Director (Paolo Ricci), whose identity team grants and removes access
- **Consulted:** IT Director, General Counsel
- **Approval threshold:** every renewal; access is time-bound and checked against effective membership
- **Required record:** access record with sponsor, contract reference, expiry and an effective-membership export ID
- **Escalation route:** CEO if a sponsor insists on access the Head of IS refuses
- **Authority basis:** board mandate; `charter.md` s.3 and s.11; P2-D07 Norvik clauses (sponsored, attributable, withdrawn when unnecessary; no permanent Domain Admin); P2-D01 policy s.6 (named authorization and periodic review); P2-D08 (break-glass is not a blanket approval for supplier identities)
- **Traceable live evidence:** RFC-P2-0002 post-implementation result DR-D08-Accountable = Role-HeadOfIS; remediation under this right: RFC-P2-0006 approved by Head of IS (effective Domain Admins 5, bg-admin-01 test passed); baseline evidence EVR-P2-0001 and EVR-P2-0002
- **Why:** `EVR-P2-0002` shows three Norvik identities with Domain Admin rights, two of them through `Norvik-Support`, and no employeeID (`gaps.csv` GAP-01 to GAP-03)

### D09 · Trigger notification for customer-data incident
- **Accountable (one):** Head of Information Security
- **Proposer:** Service Desk incident manager (classifies the incident)
- **Operational executor:** Service desk manager, through the Service Desk incident workflow
- **Consulted:** General Counsel
- **Approval threshold:** any confirmed or suspected customer-data incident; CEO escalation within 4 hours and customer notice within 24 hours of detection
- **Required record:** event log with detection, classification, escalation, recipient, decision and notice outcome
- **Escalation route:** CEO immediately; Board at its next meeting
- **Authority basis:** board mandate; `charter.md` s.10 and s.11; P2-D01 policy s.6 (escalation to accountable security and executive decision makers); P2-D09 (24-hour customer notice); JD05 (General Counsel advises on incident clocks)
- **Traceable live evidence:** RFC-P2-0002 post-implementation result DR-D09-Accountable = Role-HeadOfIS; rule applied by RFC-P2-0008 approved by Head of IS (test TST-0001 reached CEO, 24h customer workflow opened); baseline evidence EVR-P2-0005
- **Why:** `EVR-P2-0005` shows INC-2026-027 detected on 2026-11-01 and the CEO notified on 2026-11-10, with no customer-notification event (`gaps.csv` GAP-08). Telling the CEO is not notifying the customer. The timed rule was applied by RFC-P2-0008, approved by the Head of IS; test incident TST-0001 reached the CEO and opened the 24-hour customer-notification workflow.

### D10 · Set quarterly risk reporting direction
- **Accountable (one):** Security steering group
- **Proposer:** Head of Information Security
- **Operational executor:** CEO (Marten Vos), who makes the executive team report back as directed
- **Consulted:** CEO, CFO, General Counsel
- **Approval threshold:** quarterly; valid only at a quorate meeting or by written resolution
- **Required record:** committee minute stating the required measures, owners and deadlines
- **Escalation route:** Board of Directors if quorum fails or management misses a direction twice
- **Authority basis:** board mandate; `charter.md` s.3 delegates reporting direction to the Group; P2-D06 (charter with regular monitoring); P2-D04 (previous draft had no binding quorum); calendar STEER-2026-01 to -06
- **Traceable live evidence:** RFC-P2-0002 post-implementation result DR-D10-Accountable = Role-SteeringGroup; no live event exists yet for this decision; the record above is what each decision must leave
- **Why:** requiring management to report is the "monitor" act of governance. The previous group met once in six sessions without quorum (`gaps.csv` GAP-09).

### D11 · Approve staffing implementation within agreed budget
- **Accountable (one):** Head of Information Security
- **Proposer:** security team leads
- **Operational executor:** HR hiring owner, on the Head of Information Security's decision
- **Consulted:** CFO (budget check)
- **Approval threshold:** within the budget already approved
- **Required record:** staffing decision referencing the budget line
- **Escalation route:** CFO and CEO if the budget would be exceeded
- **Authority basis:** delegation within the budget approved by the Board; `charter.md` s.3; JD04 (CFO certifies budgets)
- **Traceable live evidence:** RFC-P2-0002 post-implementation result DR-D11-Accountable = Role-HeadOfIS; no live event exists yet for this decision; the record above is what each decision must leave
- **Why:** hiring within an approved budget is implementation; the CFO checks the budget but does not decide

### D12 · Escalate unresolved security-control disagreement
- **Accountable (one):** CEO
- **Proposer:** Head of Information Security or the objecting executive
- **Operational executor:** the executive named in the CEO's decision
- **Consulted:** COO, IT Director, General Counsel
- **Approval threshold:** a disagreement not resolved at the Group within one cycle, or one that blocks a release or incident deadline
- **Required record:** decision record with options considered and the outcome
- **Escalation route:** Board of Directors if the CEO is a party or the exposure exceeds appetite
- **Authority basis:** board mandate; `charter.md` s.9; P2-D02 (no charter currently resolves disputes between delivery and security); JD06 (COO has no unilateral authority to waive board risk standards)
- **Traceable live evidence:** RFC-P2-0002 post-implementation result DR-D12-Accountable = Role-CEO; no live event exists yet for this decision; the record above is what each decision must leave
- **Why:** a party to a disagreement cannot settle it (`gaps.csv` GAP-11)

---

## Part B. Critical controls: delegation and segregation

| Control | Rule in this model | Decision |
|---|---|---|
| High-risk changes | The change board must approve. The requester can never approve their own request. | D05 |
| Risk acceptance above €50,000 | Goes to the CEO, an empowered executive. An operations manager can accept only up to €50,000, and never on an expired delegation. | D03, D04 |
| Release stop | One role holds stop authority: the Head of Information Security. Only the CEO can override, with a recorded D03 acceptance. | D06 |
| Governance versus operations | The Board and Security steering group direct and review (D01, D10). Ticket processing and deployment stay with the Service Desk and IT operations as executors. | D01, D10, D07, D09 |

---

## Part C. Proposed policy versus applied state

Parts A and B are the **proposed policy**. I do **not** treat them as applied because this file exists or because a change request was submitted. They count as applied only on the three traceable proofs below. None of them was produced by editing Active Directory, database rows or approval tables directly.

| Proof | Traceable record | What it shows |
|---|---|---|
| 1. Portal approval | Change record **RFC-P2-0002** ("Apply rights.md"), workflow history | SUBMITTED, then PENDING_APPROVAL (sent to CEO), then APPROVED by CEO (Marten Vos), then EXECUTING, then APPLIED at 2026-12-10T05:19:35Z |
| 2. Post-implementation evidence | RFC-P2-0002 post-implementation results | Role groups DR-D01-Accountable to DR-D12-Accountable mapped as below; four rule tests returned the expected result |
| 3. Lab state | Check my lab "State: rights applied: passed" | Token `CORVANT{43cccd93cfd938a2f19a18f2}` stored in `3-flags.txt` |

Role groups after RFC-P2-0002:

| Group | Mapped role |
|---|---|
| DR-D01-Accountable | Role-Board |
| DR-D02-Accountable | Role-GeneralCounsel |
| DR-D03-Accountable | Role-CEO |
| DR-D04-Accountable | Role-OperationsManager |
| DR-D05-Accountable | Role-ChangeBoard |
| DR-D06-Accountable | Role-HeadOfIS |
| DR-D07-Accountable | Role-ITDirector |
| DR-D08-Accountable | Role-HeadOfIS |
| DR-D09-Accountable | Role-HeadOfIS |
| DR-D10-Accountable | Role-SteeringGroup |
| DR-D11-Accountable | Role-HeadOfIS |
| DR-D12-Accountable | Role-CEO |

Rule tests recorded in RFC-P2-0002:

| Test | Result | Expected |
|---|---|---|
| High-risk change approved by its own requester, no change board | blocked | blocked |
| High-risk change with change board approval | allowed | allowed |
| €420,000 risk accepted by an operations manager | blocked | blocked |
| €40,000 risk accepted by an operations manager | allowed | allowed |

Service Desk settings submitted in RFC-P2-0002: change board approval for high-risk changes = Required; requester may also approve = Blocked; risk acceptance limit for operational managers = 50000; approval routed to CEO (Marten Vos).
