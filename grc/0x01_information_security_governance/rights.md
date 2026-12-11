# rights.md: Decision-Rights Catalogue, Corvant Logistics

| Field | Value |
|---|---|
| Document | Decision-rights catalogue (`rights.md`) |
| Owner | Head of Information Security (Nadia Hartmann), as maintainer. The model's authority comes from the Board mandate and the CEO approval below. The owner's job title is not the source of that authority. |
| Authority for the model | **P2-D06** Board resolution of 20 Nov 2026. It requested a Security Governance Charter with decision rights, escalation, quorum, regular monitoring and authorities by the March 2027 board. It did not authorize self-approval of changes or manager-only acceptance of high material risks. Applying this catalogue to the live environment was routed for approval to the **CEO (Marten Vos)** through portal change request **RFC-P2-0001** ("Apply rights.md"). Part C gives its status. |
| Delegation basis | **P2-D03** Delegation of authority schedule, version 2026-09 |
| Policy basis | **P2-D01** Information security policy v2.1, s.4 and s.6 |
| Charter link | `charter.md` (draft for the March 2027 board): s.3 reserved and delegated decisions, s.7 records and exception register, s.9 escalation route, s.10 agenda entry triggers, s.11 oversight thresholds |
| Scope | **Exactly D01–D12** as listed in `data/decision_rights_catalogue.csv`. No other decisions are covered. |
| Status | Proposed policy. It is shown as applied only on the portal evidence in Part C. |

**Authorisation principle.** A job title alone never authorises a decision. Each accountable authority below holds its right because of a written source: the board mandate (P2-D06), the delegation schedule (P2-D03), the policy (P2-D01) or a `charter.md` section. A job description (JD01–JD06) supports the allocation but does not create the right on its own.

**Single-accountability rule.** Each decision has exactly one accountable authority. Where that authority is a body (Board of Directors, Change board, Security steering group), the body decides **as one body by a recorded decision under its chair**. No individual member acts for the body alone. The proposer and the operational executor are always different roles from the accountable authority. Under P2-D01 s.4, a requester can never be the sole final approver of its own request.

**Evidence convention.** Every evidence ID cited here is a portal export or request that exists in the Corvant Service Desk for phase P2. Each export carries its own SHA-256, listed in Part C. Where no operational export applies to a decision, the traceable record is the written authority (P2-D… / JD… / `charter.md` section) together with that decision's role-group mapping in RFC-P2-0001. This file does not cite any hidden artifact, requester identity or approval record that is not on the portal.

---

## Allocation summary

| ID | Decision | Accountable (exactly one) | Proposer | Operational executor |
|---|---|---|---|---|
| D01 | Approve annual information security strategy | Board of Directors (decides as one body by a recorded decision under its chair) | Head of Information Security (Nadia Hartmann) | CEO (Marten Vos), through executive management |
| D02 | Approve exceptions to customer security schedule | General Counsel (Ana Ferreira) | COO (Jonas Becker), as business delivery owner requesting the exception | Head of Information Security (Nadia Hartmann), who implements compensating controls |
| D03 | Accept risk exposure above €50,000 | CEO (Marten Vos) | Operations manager (risk owner raising the acceptance request) | Head of Information Security (Nadia Hartmann), who records the acceptance and monitors it in the exception register |
| D04 | Accept risk exposure up to €50,000 | Operations manager | Head of Information Security (Nadia Hartmann), who supplies the documented risk assessment | IT Director (Paolo Ricci), who implements the compensating controls |
| D05 | Authorize emergency high-risk production change | Change board (decides as one body by a recorded decision under its chair; the requester is excluded) | Change requester (the role raising the RFC) | IT Director (Paolo Ricci), who implements the approved change |
| D06 | Stop a production release with open critical security finding | Head of Information Security (Nadia Hartmann) | Security reviewer who owns the critical finding | IT Director (Paolo Ricci), who halts the release pipeline |
| D07 | Approve routine patch deployment | IT Director (Paolo Ricci) | Patch requester (IT operations first-line service owner) | IT operations engineer, who deploys the patch |
| D08 | Approve supplier privileged access renewal | Head of Information Security (Nadia Hartmann) | Internal access sponsor for the Norvik engagement (IT Director, Paolo Ricci) | Directory administrator (IT operations), who grants, constrains or withdraws access |
| D09 | Trigger notification for customer-data incident | Head of Information Security (Nadia Hartmann) | Security incident lead (security office, second line) | General Counsel (Ana Ferreira), who issues the contractual customer notice |
| D10 | Set quarterly risk reporting direction | Security steering group, chaired by the CEO (decides as one body by a recorded decision under its chair; quorum required) | Head of Information Security (Nadia Hartmann) | Security office risk reporting analyst, who produces the quarterly report |
| D11 | Approve staffing implementation within agreed budget | Head of Information Security (Nadia Hartmann) | Security team lead (hiring manager) | HR / recruitment function |
| D12 | Escalate unresolved security-control disagreement | CEO (Marten Vos) | Disputing party that raises the escalation (Head of Information Security or business owner, e.g. COO) | Governance secretariat, which records the decision in the `charter.md` s.7 register |

---

## Part A: Decision entries

### D01: Approve annual information security strategy

- **Accountable (one):** Board of Directors (decides as one body by a recorded decision under its chair)
- **Proposer:** Head of Information Security (Nadia Hartmann)
- **Operational executor:** CEO (Marten Vos), through executive management
- **Consulted:** CFO (Clara Lindgren) on budget certification (JD04); IT Director (Paolo Ricci); General Counsel (Ana Ferreira); Security steering group
- **Approval threshold:** Every annual strategy and any in-year material change to it. This is a reserved board decision (`charter.md` s.3).
- **Required record:** Board minute recording the resolution, with the strategy version attached (`charter.md` s.7)
- **Escalation route:** This is the top of the governance chain. Disagreements during drafting go through D12 (CEO) before board submission (`charter.md` s.9). The item enters the agenda under `charter.md` s.10.
- **Authority basis:** P2-D06 board mandate; P2-D03 (the board retains oversight of enterprise risk appetite); `charter.md` s.3; JD02 (Head of IS establishes security requirements)
- **Traceable evidence:** RFC-P2-0001 role-group mapping **DR-D01-Accountable = Role-Board** (Part C); written authority record P2-D06
- **Why:** Strategy sets the enterprise risk appetite, and P2-D03 reserves oversight of that to the board. The Head of IS drafts the strategy and executive management delivers it, so the board is not marking its own work.

### D02: Approve exceptions to customer security schedule

- **Accountable (one):** General Counsel (Ana Ferreira)
- **Proposer:** COO (Jonas Becker), as business delivery owner requesting the exception
- **Operational executor:** Head of Information Security (Nadia Hartmann), who implements compensating controls
- **Consulted:** Head of Information Security (security impact); CFO (financial exposure); CEO where escalation applies
- **Approval threshold:** Every exception to the Halden customer security schedule (P2-D09). No exception may remove the 24-hour customer-notification path. Exceptions that touch a material customer commitment, or whose risk exposure exceeds €50,000, also need CEO acceptance (D03) and board oversight reporting (P2-D03; `charter.md` s.11).
- **Required record:** Signed exception entry in the exception register, giving clause, rationale, compensating control and expiry date (`charter.md` s.7)
- **Escalation route:** General Counsel → CEO (D03/D12) → Board (material customer commitments, P2-D03; `charter.md` s.9/s.10)
- **Authority basis:** P2-D03 (no binding contractual duty may be waived under operational delegation; the board retains oversight of material customer commitments); JD05 (General Counsel interprets customer notification contracts and incident clocks); P2-D09; `charter.md` s.3
- **Traceable evidence:** RFC-P2-0001 role-group mapping **DR-D02-Accountable = Role-GeneralCounsel** (Part C); written authority records P2-D09 and JD05
- **Why:** An exception to a customer schedule is a contractual waiver, so the person who interprets those contracts decides it. The COO, who wants the exception, cannot grant it to himself (JD06; P2-D01 s.4).

### D03: Accept risk exposure above €50,000

- **Accountable (one):** CEO (Marten Vos)
- **Proposer:** Operations manager (risk owner raising the acceptance request)
- **Operational executor:** Head of Information Security (Nadia Hartmann), who records the acceptance and monitors it in the exception register
- **Consulted:** CFO (Clara Lindgren); General Counsel (Ana Ferreira) where a contractual duty is affected; COO (Jonas Becker)
- **Approval threshold:** Any single risk acceptance with exposure **above €50,000**, or any acceptance that waives a binding contractual duty at any amount. Operations managers cannot accept these.
- **Required record:** Documented CEO acceptance decision with amount, owner, compensating controls and review date, entered in the exception register (`charter.md` s.7). It is reported for documented oversight under `charter.md` s.11.
- **Escalation route:** CEO → Board where the exposure is material to enterprise risk appetite or affects a material regulatory or customer commitment (P2-D03; `charter.md` s.9/s.10)
- **Authority basis:** P2-D03 (acceptance above €50,000 requires an appropriately authorized executive decision and documented oversight); P2-D06 (no manager-only acceptance of high material risks); P2-D01 s.4; JD01 (CEO accountable for risk decisions delegated by the board); `charter.md` s.3, s.11
- **Traceable evidence:** RFC-P2-0001 role-group mapping **DR-D03-Accountable = Role-CEO** and the €420,000 rule test (Part C). Written records of the baseline gap in the P2 pack risk-acceptance emails: €180,000 accepted by an operations manager "without CEO referral" (22 Sep 2026), and €420,000 accepted by a regional operations manager with "no board escalation" (16 Oct 2026).
- **Why:** Two acceptances above the delegated limit were made by managers alone, which P2-D03 and P2-D06 forbid. Routing them to the CEO puts the decision with the executive whom the board delegated to.

### D04: Accept risk exposure up to €50,000

- **Accountable (one):** Operations manager
- **Proposer:** Head of Information Security (Nadia Hartmann), who supplies the documented risk assessment
- **Operational executor:** IT Director (Paolo Ricci), who implements the compensating controls
- **Consulted:** CFO where budget is affected; General Counsel where any contractual term is involved
- **Approval threshold:** Financial risk exposure **up to and including €50,000**, provided no binding contractual duty is waived. An operations manager may not accept a risk that they raised themselves (P2-D01 s.4).
- **Required record:** Risk acceptance entry in the exception register, giving amount, assessment reference, controls and expiry (`charter.md` s.7)
- **Escalation route:** Above €50,000, or where a contractual duty is affected → D03 (CEO) → Board (`charter.md` s.9)
- **Authority basis:** P2-D03 (operational managers may accept up to €50,000 provided no binding contractual duty is waived); P2-D01 s.4 (risk acceptance follows the delegation schedule); `charter.md` s.3
- **Traceable evidence:** RFC-P2-0001 role-group mapping **DR-D04-Accountable = Role-OperationsManager**, the Service Desk operational manager limit of 50000, and the €40,000 rule test (Part C)
- **Why:** Low-value risks are decided close to the operation, within the delegated ceiling. The €50,000 limit is enforced in the Service Desk rather than left to individual judgement.

### D05: Authorize emergency high-risk production change

- **Accountable (one):** Change board (decides as one body by a recorded decision under its chair; the requester is excluded from the decision)
- **Proposer:** Change requester (the role raising the RFC)
- **Operational executor:** IT Director (Paolo Ricci), who implements the approved change
- **Consulted:** Head of Information Security (Nadia Hartmann); affected service owners
- **Approval threshold:** **Every** high-risk production change, including emergency changes, needs independent change-board approval. The requester may never be the sole or final approver. An emergency change may proceed only under the documented retrospective emergency procedure (P2-D03), and the change board must record its decision retrospectively.
- **Required record:** Change-board decision recorded on the change in the Service Desk, with requester and approvers distinct. For emergencies, the retrospective change-board record is linked to the same change (`charter.md` s.7).
- **Escalation route:** Change board → Head of IS / IT Director disagreement → D12 (CEO) (`charter.md` s.9)
- **Authority basis:** P2-D03 (high-risk production changes need independent change-board approval except under the documented retrospective emergency procedure); P2-D06 (no self-approval of changes); P2-D01 s.4; JD03 (IT Director owns technical implementation subject to approval controls); `charter.md` s.3
- **Traceable evidence:** RFC-P2-0001 role-group mapping **DR-D05-Accountable = Role-ChangeBoard**, the Service Desk settings and the two high-risk change rule tests (Part C). Baseline exports: **EVR-P2-0001** (Service desk change records 2026-07-01 to 2026-12-31: 150 changes, 18 high-risk; CHG-2026-118 and CHG-2026-144 are high-risk, approved by their own requester, with no change-board decision and no retrospective approval). **EVR-P2-0002** (approval walkthrough of CHG-2026-118: requested, approved by the same requester three minutes later, "no change board decision recorded", status approved).
- **Why:** The exports show high-risk changes approved by their own requesters. An independent body decision with the requester blocked closes that gap.

### D06: Stop a production release with open critical security finding

- **Accountable (one):** Head of Information Security (Nadia Hartmann). **This is the single role with release-stop authority.**
- **Proposer:** Security reviewer who owns the critical finding
- **Operational executor:** IT Director (Paolo Ricci), who halts the release pipeline
- **Consulted:** COO (Jonas Becker) as business delivery owner; release owner
- **Approval threshold:** Any production release with an **open critical** security finding. The stop takes effect when the Head of IS decides. It is lifted only when the finding is closed, or after a D12 CEO decision that is recorded as a risk acceptance under D03.
- **Required record:** Release-stop decision recorded against the release record, with the finding reference (`charter.md` s.7)
- **Escalation route:** Business delivery objection → D12 (CEO) (`charter.md` s.9). The release stays stopped while the escalation is pending. The COO has no unilateral override (JD06).
- **Authority basis:** P2-D06 board mandate (decision rights and escalation); P2-D02 (no charter resolved disputes between business delivery and security release gates); P2-D11; JD02; JD06; `charter.md` s.3, s.9
- **Traceable evidence:** RFC-P2-0001 role-group mapping **DR-D06-Accountable = Role-HeadOfIS** (Part C). Written record P2-D11: release record REL-2026-044 (19 Dec 2026) shipped with a critical finding open because no role was empowered to stop it.
- **Why:** REL-2026-044 shipped because no one held the stop. Giving that power to one named role removes the ambiguity.

### D07: Approve routine patch deployment

- **Accountable (one):** IT Director (Paolo Ricci)
- **Proposer:** Patch requester (IT operations first-line service owner)
- **Operational executor:** IT operations engineer, who deploys the patch
- **Consulted:** Head of Information Security on patch priority and security requirements (JD02)
- **Approval threshold:** Only patches classified as routine (not high-risk). Any patch classified high-risk becomes a D05 change-board decision. The IT Director may not approve a patch request that he raised himself (P2-D01 s.4).
- **Required record:** Approved change record in the Service Desk with requester, approver and implementer distinct (`charter.md` s.7)
- **Escalation route:** Reclassification to high-risk → D05 (Change board). Disagreement with the Head of IS → D12 (CEO) (`charter.md` s.9).
- **Authority basis:** JD03 (IT Director owns technical implementation subject to approval controls); P2-D03 (only high-risk changes require the change board); P2-D01 s.4; `charter.md` s.3
- **Traceable evidence:** RFC-P2-0001 role-group mapping **DR-D07-Accountable = Role-ITDirector** (Part C); written authority record JD03
- **Why:** Routine patching stays with the technical owner for speed. The high-risk boundary keeps riskier work with the change board.

### D08: Approve supplier privileged access renewal

- **Accountable (one):** Head of Information Security (Nadia Hartmann)
- **Proposer:** Internal access sponsor for the Norvik engagement (IT Director, Paolo Ricci)
- **Operational executor:** Directory administrator (IT operations), who grants, constrains or withdraws access
- **Consulted:** General Counsel (Norvik contract clauses); COO where service delivery depends on the access
- **Approval threshold:** Every renewal of supplier privileged access. Access must be named, sponsored, attributable, time-bound and periodically reviewed. Permanent, unconstrained Domain Admin privileges are never approvable.
- **Required record:** Named authorization on the access request, with sponsor, account, scope, expiry and review date (`charter.md` s.7)
- **Escalation route:** Sponsor dispute → D12 (CEO) (`charter.md` s.9)
- **Authority basis:** P2-D01 s.6 (supplier privileged identities require named authorization and periodic review); P2-D07 (access sponsored, attributable, withdrawn when unnecessary; no permanent unconstrained Domain Admin privileges); JD02; `charter.md` s.3
- **Traceable evidence:** RFC-P2-0001 role-group mapping **DR-D08-Accountable = Role-HeadOfIS** (Part C). Baseline export **EVR-P2-0004**: Domain Admins effective membership with nested groups expanded, directory snapshot as of 2027-01-08. It shows 8 effective user accounts, of which three are Norvik partner accounts: norvik-admin-1 is a direct member, and norvik-admin-2 and norvik-admin-3 are members via Norvik-Support. This catalogue does not claim that this access has been removed.
- **Why:** Nested group membership gives Norvik accounts Domain Admin rights that are not visible from direct membership. Named, reviewed renewals approved by security are the control for that.

### D09: Trigger notification for customer-data incident

- **Accountable (one):** Head of Information Security (Nadia Hartmann)
- **Proposer:** Security incident lead (security office, second line)
- **Operational executor:** General Counsel (Ana Ferreira), who issues the contractual customer notice
- **Consulted:** CEO (Marten Vos); COO (Jonas Becker)
- **Approval threshold:** Any customer-data incident. The decision must be taken in time to meet the **24-hour** customer-notification path (P2-D09), and it must rest on a documented assessment of notification clocks.
- **Required record:** Incident record with the documented clock assessment, the notification decision and its timestamp (`charter.md` s.7)
- **Escalation route:** Incident lead → Head of IS → CEO (executive decision maker under P2-D01 s.6) → Board where a material customer commitment is affected (`charter.md` s.9/s.10)
- **Authority basis:** P2-D01 s.6 (customer-data incidents escalate to accountable security and executive decision makers with a documented assessment of customer-notification clocks); P2-D09; JD05; `charter.md` s.3, s.9
- **Traceable evidence:** RFC-P2-0001 role-group mapping **DR-D09-Accountable = Role-HeadOfIS** (Part C). Baseline export **EVR-P2-0003**: INC-2026-027 full event history (14 events, category customer_data). It was detected 2026-11-01T00:00Z, handled only between service desk and operations, and the CEO was notified 2026-11-10T00:00Z. No event shows the Head of IS or a notification-clock assessment.
- **Why:** INC-2026-027 took nine days to reach the CEO, which is incompatible with 24-hour notice. A single trigger owner, with a documented clock assessment, makes the deadline achievable.

### D10: Set quarterly risk reporting direction

- **Accountable (one):** Security steering group, chaired by the CEO (decides as one body by a recorded decision under its chair; valid only when quorate)
- **Proposer:** Head of Information Security (Nadia Hartmann)
- **Operational executor:** Security office risk reporting analyst, who produces the quarterly report
- **Consulted:** CFO (Clara Lindgren); COO (Jonas Becker); IT Director (Paolo Ricci); General Counsel (Ana Ferreira)
- **Approval threshold:** Once per quarter. A direction is valid only if it is taken at a meeting that meets the binding quorum set in `charter.md`. Inquorate meetings may not decide.
- **Required record:** Steering group minute recording attendance, quorum and the decision (`charter.md` s.7)
- **Escalation route:** Steering group → Board (`charter.md` s.9). Breaches of oversight thresholds go on the board agenda (`charter.md` s.10, s.11).
- **Authority basis:** P2-D06 (charter with quorum and regular monitoring); P2-D04 (the previous draft had no binding quorum; 1 of 6 meetings held in 2026, without quorum); `charter.md` s.3, s.11
- **Traceable evidence:** RFC-P2-0001 role-group mapping **DR-D10-Accountable = Role-SteeringGroup** (Part C); written record P2-D04
- **Why:** The previous steering group could not decide anything validly. A body decision under a binding quorum makes risk reporting a real, recorded direction.

### D11: Approve staffing implementation within agreed budget

- **Accountable (one):** Head of Information Security (Nadia Hartmann)
- **Proposer:** Security team lead (hiring manager)
- **Operational executor:** HR / recruitment function
- **Consulted:** CFO (Clara Lindgren), who certifies the budget (JD04)
- **Approval threshold:** Only staffing actions within the budget already certified by the CFO. Anything beyond that budget is outside this decision and goes to the CEO.
- **Required record:** Staffing approval referencing the certified budget line (`charter.md` s.7)
- **Escalation route:** Over budget, or dispute → D12 (CEO) → Security steering group / Board as applicable (`charter.md` s.9)
- **Authority basis:** P2-D03 (delegation schedule); JD02; JD04 (CFO certifies budgets); `charter.md` s.3
- **Traceable evidence:** RFC-P2-0001 role-group mapping **DR-D11-Accountable = Role-HeadOfIS** (Part C); written authority record JD04
- **Why:** Implementing an already-certified budget is an operational call for the function head. The budget itself stays with the CFO's certification.

### D12: Escalate unresolved security-control disagreement

- **Accountable (one):** CEO (Marten Vos)
- **Proposer:** Disputing party that raises the escalation (Head of Information Security or business owner, e.g. COO)
- **Operational executor:** Governance secretariat, which records the decision in the `charter.md` s.7 register
- **Consulted:** Both disputing parties; General Counsel where contractual duties are involved; CFO where financial exposure is involved
- **Approval threshold:** Any security-control disagreement not resolved at the accountable level of D01–D11. The control that is in dispute (for example a D06 release stop) stays in force until the CEO decides.
- **Required record:** CEO decision record with each party's position and the rationale (`charter.md` s.7)
- **Escalation route:** CEO → Board where the matter touches enterprise risk appetite or a material regulatory or customer commitment (P2-D03; `charter.md` s.9, s.10)
- **Authority basis:** P2-D06 (escalation route required); P2-D02 (no charter resolves disputes between business delivery and security release gates); JD01; JD06 (COO has no unilateral authority to waive board risk standards); `charter.md` s.9
- **Traceable evidence:** RFC-P2-0001 role-group mapping **DR-D12-Accountable = Role-CEO** (Part C); written records P2-D02 and P2-D11
- **Why:** The absence of a dispute-resolution route let REL-2026-044 ship. One final escalation point, with board oversight above it, closes that gap.

---

## Part B: Critical controls

| Control | Decision(s) | Rule | Enforcement / evidence |
|---|---|---|---|
| Independent change-board approval for high-risk changes; requester self-approval blocked | D05 (D07 when a patch is reclassified high-risk) | The change board decides as one body. The requester is never the sole or final approver. Emergency changes follow only the documented retrospective procedure. | Service Desk settings and rule tests in RFC-P2-0001 (Part C). Baseline gap: EVR-P2-0001 and EVR-P2-0002 (CHG-2026-118, CHG-2026-144). |
| Risk acceptance above €50,000 routed to an empowered executive | D03 (CEO) / D04 (Operations manager ≤ €50,000) | Above €50,000, or any contractual waiver, goes to the CEO, with board oversight for material risk | Operational manager limit of 50000 and the €420,000 / €40,000 rule tests in RFC-P2-0001 (Part C). Baseline gap: P2 pack emails (€180,000 on 22 Sep 2026; €420,000 on 16 Oct 2026). |
| One role with release-stop authority | D06 | The Head of Information Security alone can stop a release with an open critical finding. The stop holds until the CEO decides under D12. | RFC-P2-0001 mapping DR-D06-Accountable = Role-HeadOfIS. Gap record: P2-D11 / REL-2026-044. |
| Separation of governance from operations | D01, D03, D05, D10, D12 vs D04, D07, D11 | Governance bodies and executives (Board, CEO, Change board, Steering group) decide. Operational roles propose and execute. Accountable, proposer and executor are three different roles for every decision. | Allocation summary above; RFC-P2-0001 role-group mapping (Part C); P2-D06; P2-D03 |

---

## Part C: Proposed policy versus applied state

This file is a **proposed policy**. It is claimed as **applied** in the live directory / Service Desk environment **only** because all three of the following are on record in the Corvant Service Desk portal (phase P2 · Who Decides):

1. **Portal approval.** Change request **RFC-P2-0001** "Apply rights.md (decision rights and approval rules)" was routed to the CEO and moved SUBMITTED → PENDING_APPROVAL ("Sent to CEO (Marten Vos) for approval") → **APPROVED** ("Approved by CEO (Marten Vos)") → EXECUTING → **APPLIED** at **2026-12-12T03:54:32Z** (portal time, UTC). The workflow records the result as "Post-implementation check: passed".
2. **Post-implementation results and rule tests.** These are recorded on RFC-P2-0001 and reproduced below.
3. **Lab state flag.** Check my lab returns "State: rights applied: passed" with token `CORVANT{43cccd93cfd938a2f19a18f2}`, which is stored in `3-flags.txt`.

If any one of these three were missing, this catalogue would be described only as a proposal. The CEO approval of RFC-P2-0001 authorises only the application of this catalogue. It is not an approval of any individual decision D01–D12.

**Nothing was changed directly in AD, database rows or approval tables.** The role groups and Service Desk rules were changed only by the approved portal workflow RFC-P2-0001. The evidence exports EVR-P2-0001 to EVR-P2-0004 are read-only. Any further claim that needs VM evidence not shown in this file must cite a traceable portal export ID; this file cites none that is not listed here.

**Reference submitted with RFC-P2-0001:** `rights.md draft sha256:6a80da6bf537d3f33644ef027fd775509a6b388c32acf59a92614b1cff016c50`. This is the hash of this file before the RFC ID and Part C were inserted. Those two edits were the only changes after submission, and the decision allocations are unchanged.

### Post-implementation role-group mapping (RFC-P2-0001)

| Decision | Directory role group | Applied role |
|---|---|---|
| D01 | DR-D01-Accountable | Role-Board |
| D02 | DR-D02-Accountable | Role-GeneralCounsel |
| D03 | DR-D03-Accountable | Role-CEO |
| D04 | DR-D04-Accountable | Role-OperationsManager |
| D05 | DR-D05-Accountable | Role-ChangeBoard |
| D06 | DR-D06-Accountable | Role-HeadOfIS |
| D07 | DR-D07-Accountable | Role-ITDirector |
| D08 | DR-D08-Accountable | Role-HeadOfIS |
| D09 | DR-D09-Accountable | Role-HeadOfIS |
| D10 | DR-D10-Accountable | Role-SteeringGroup |
| D11 | DR-D11-Accountable | Role-HeadOfIS |
| D12 | DR-D12-Accountable | Role-CEO |

### Rule tests (RFC-P2-0001)

| Test | Expected | Result |
|---|---|---|
| High-risk change approved by its own requester, no change board | Blocked | Blocked |
| High-risk change with change-board approval | Allowed | Allowed |
| €420,000 risk accepted by an operations manager | Blocked | Blocked |
| €40,000 risk accepted by an operations manager | Allowed | Allowed |

### Service Desk settings submitted and applied with RFC-P2-0001

| Setting | Value |
|---|---|
| High-risk changes: change board approval | Required |
| High-risk changes: requester may also approve | Blocked |
| Risk acceptance limit for operational managers (EUR) | 50000 |

### Evidence exports cited in this file

| Export | Source | Scope | Rows | SHA-256 |
|---|---|---|---|---|
| EVR-P2-0001 | Service desk: change records | 2026-07-01 to 2026-12-31 | 150 | cbdf7d99dfcd4893b4e12586ba98ec46c6277cd33f123dece6ee195353018cec |
| EVR-P2-0002 | Service desk: change approval walkthrough | CHG-2026-118 | 4 | 0f366fb28e0879cf27ff1a5653c94649ffb866dc358a0fc97e84bd979c664191 |
| EVR-P2-0003 | Service desk: incident record | INC-2026-027, full event history | 14 | f0873d02382b7f73419ec84d574f886d15d56785696680d2b667782b4b58d395 |
| EVR-P2-0004 | Directory: privileged group membership | Domain Admins, effective (nested expanded), as of 2027-01-08 | 8 | 3265f5ad1c371b51a5bdeca8ae2ff8b89353725c40cce15695b61d59c47b7449 |
