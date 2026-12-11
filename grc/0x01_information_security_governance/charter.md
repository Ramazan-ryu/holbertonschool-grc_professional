# Charter of the Corvant Logistics Security Steering Group

**Submitted to:** Board of Directors, March 2027 meeting
**Prepared by:** GRC Lead, for Nadia Hartmann, Head of Information Security, sponsored by Marten Vos, CEO
**Mandate source:** Board resolution of 20 November 2026 (P2-D06), which requested a Security Governance Charter with decision rights, escalation, quorum, regular monitoring and authorities by the March 2027 board meeting, and did not authorize self-approval of changes or manager-only acceptance of high material risks
**Companion document:** `rights.md` (decision-rights catalogue D01 to D12, applied in the Service Desk as RFC-P2-0002)

---


## 0. What this charter replaces

The board secretary's template (P2-D10) is marked "template, not approved" and deliberately models poor governance. The existing draft steering charter (P2-D04) has no binding quorum or decision-recording rule. This charter replaces their weak clauses as follows:

| Template clause (P2-D10) | Problem | Replaced by |
|---|---|---|
| Purpose: "review all tickets and direct IT daily" | Turns governance into operations | s.1: evaluate, direct and monitor; operations stay with management |
| Chair: IT Director | The operator would oversee his own work | s.4: CEO chairs; CFO deputy; independent challenge member |
| Membership: "one representative chosen by IT" | No executive authority, no independence | s.4: named executives with votes and named alternates |
| Quorum: "any attendee" | One person can bind the company | s.5: four voting members incl. chair or deputy and one non-proposer |
| Frequency: "whenever convenient" | Five of six 2026 sessions were cancelled (calendar STEER-2026-01 to -06) | s.6: monthly, urgent meetings, written resolutions |
| Risk acceptance: "any department manager may approve any risk" | Contradicts the EUR 50,000 ceiling in P2-D03 | s.3 and s.10: above EUR 50,000 only the CEO (rights.md D03) |
| Release: "go-live deadlines override all security concerns" | How REL-2026-044 shipped with an open critical finding (P2-D11) | s.10: release stop by Head of IS (D06); CEO override only with recorded D03 acceptance |
| Reporting: "no board report required" | Board cannot monitor | s.8 and s.11: quarterly oversight pack to the Board |

## 1. Purpose

The Security Steering Group (the "Group") exists so that the Board of Directors can rely on information security being **evaluated, directed and monitored**, not merely discussed. The Group:

- **evaluates** security risk, exceptions and incidents against the risk appetite set by the Board;
- **directs** management by issuing recorded directions with an owner and a deadline;
- **monitors** whether management has carried those directions out, using evidence rather than presentations.

The Group does not run operations. Scheduling changes, triaging tickets and deploying patches remain with management, including the weekly operations meeting.

## 2. Scope

The Group covers information security risk across Corvant Logistics, including suppliers with access to Corvant systems (such as Norvik IT Services) and contractual security obligations to customers (such as the Halden security schedule).

## 3. Decisions reserved and delegated

| Reserved to the Board of Directors | Delegated to the Group | Left with management (reported to the Group) |
|---|---|---|
| D01: approve the annual information security strategy | D10: set quarterly risk reporting direction and the measures management must report | D04: risk acceptance up to EUR 50,000 by the operations manager under a current written delegation |
| Set the risk appetite and the limit above which risk goes to the Board | Review every D03 acceptance (above EUR 50,000) taken by the CEO, and recommend revocation if needed | D05: high-risk and emergency changes, decided by the change board |
| Decide any matter escalated under section 9 | Maintain the exception register, including D02 exceptions decided by General Counsel | D06: release stop by the Head of Information Security |
| Mandate, amend or dissolve this Group | Track every direction until closed | D07 to D09, D11: routine patching, supplier access renewal, incident notification trigger, staffing within budget |

Where `rights.md` names an individual as accountable (for example the CEO for D03, or the Head of Information Security for D06), the Group does **not** take that decision away from them. The Group checks that the decision was taken by the right authority and recorded, and it escalates when it was not.

## 4. Composition

| Role | Holder | Vote |
|---|---|---|
| Chair | CEO (Marten Vos) | Yes |
| Deputy chair (chairs when the CEO is absent or conflicted) | CFO (Clara Lindgren) | Yes |
| Member | COO (Jonas Becker) | Yes |
| Member | General Counsel (Ana Ferreira) | Yes |
| Member and proposer of security business | Head of Information Security (Nadia Hartmann) | Yes |
| Member | IT Director (Paolo Ricci) | Yes |
| Independent challenge | A non-executive director nominated by the Board (or Internal Audit, if the Board so decides) | No vote; may require any item to be minuted with an objection and escalated to the Board |
| Secretary | Office of the Board Secretary | No vote |

**Alternates.** Each voting member names one alternate in writing at the start of the year. An alternate counts towards quorum only if named in advance. A member cannot appoint an alternate on the day of a meeting.

**Conflicts of interest.** At the start of every meeting each member declares any interest in an agenda item, for example the requester of a change, the owner of a risk or the sponsor of a supplier. The secretary records the declaration. A conflicted member may speak but neither votes nor counts towards quorum for that item. A requester can never approve their own request; this is also enforced in the Service Desk (RFC-P2-0002 rule test: self-approval blocked).

## 5. Quorum and valid decisions

- **Quorum:** four voting members or named alternates, including the Chair or Deputy Chair, and at least one member who is not the proposer of the item.
- An inquorate meeting may discuss and gather information. It **cannot** take decisions, accept risk or approve exceptions. Its notes must be headed "No quorum: no decisions taken".
- A decision is valid only when it is taken at a quorate meeting or by written resolution (section 6), and recorded in the minutes with: decision ID, decision text, authority used (`rights.md` row), evidence considered (evidence IDs), votes, declared conflicts, owner and deadline.

**Lesson from the record.** In 2026 the existing steering group had six sessions scheduled (15 July to 2 December). Five were cancelled with no minutes, and the only one held, on 9 September 2026, lacked quorum and recorded no risk decision (calendar STEER-2026-01 to -06; P2-D04; `gaps.csv` GAP-09). Under this charter, that pattern cannot leave a decision untaken: section 9 moves any item still undecided after one inquorate or cancelled meeting to the CEO or the Board.

**No retroactive effect.** This charter applies to decisions taken after its adoption by the Board. It does not validate any earlier decision taken without quorum or outside delegated authority, including the 2026 acceptances of EUR 180,000 and EUR 420,000 exposures (`gaps.csv` GAP-06, GAP-07). Any such decision still relied upon must be re-submitted to the competent authority and recorded as a new decision.

## 6. Meetings

- **Cadence:** monthly, with a quarterly meeting that reviews the full oversight pack (section 10) before it goes to the Board.
- **Urgent meetings:** the Chair, Deputy Chair or Head of Information Security may call one at 24 hours' notice. Remote attendance counts towards quorum.
- **Written resolution:** when a decision is needed before a meeting can be held, the secretary circulates the proposal and evidence. The resolution is valid if a quorum of members approves it in writing within 24 hours and no member objects. Any objection moves the item to an urgent meeting or to section 9.
- **Cancellation:** a meeting may be cancelled only by the Chair, with the reason recorded. Agenda items requiring a decision are automatically carried to the next meeting and become subject to section 9.

## 7. Records

The secretary maintains, and makes available to the Board and auditors:

1. **Minutes** of every meeting, including inquorate ones, within five business days.
2. **Decision log** with decision ID, authority, evidence IDs, votes and conflicts.
3. **Action register:** each direction has one owner, a deadline and a status. Actions are closed only on evidence.
4. **Exception register:** every accepted risk and every exception to a customer schedule, with approver, amount, expiry date and review date.

## 8. Direction to management and reporting back

| | Direction (Group to management) | Reporting back (management to Group) |
|---|---|---|
| Form | Recorded decision with owner, deadline and expected outcome | Status against each open direction |
| Who | The Group (or the authority named in `rights.md`) | The owner named in the direction |
| Minimum evidence | Evidence considered, cited by ID | A primary record showing the result in the live system: a Service Desk change record (RFC ID), an evidence export (EVR ID) or a test result. A slide or verbal update is not enough |
| Example | "Remove all external identities from Domain Admins, including nested paths, without affecting break-glass access" | RFC-P2-0006 applied; effective Domain Admins reduced to 5; nightly `bg-admin-01` test passed |

**Missed deadlines.** A direction missed once: the owner explains the cause and proposes a new date, which the Group accepts or rejects. A direction missed twice: the item goes automatically to the CEO and is reported to the Board at its next meeting.

## 9. Escalation route

| Trigger | Route | Deadline |
|---|---|---|
| Quorum fails, or a meeting is cancelled, with a decision pending | Items within an executive's authority under `rights.md` (for example D03 or D12) go to that executive (normally the CEO). Items reserved to the Board go to the Board Chair | Decision within 5 business days, recorded in the decision log |
| Quorum fails twice in a row | Board Chair informed; the Board decides whether to reconstitute the Group | Next Board meeting |
| An executive objects to a Group decision | The objection is minuted. D12 applies: the CEO decides. If the CEO is a party, the Board decides | 5 business days |
| An overdue action creates exposure above EUR 50,000 or affects customer data | CEO immediately; Board informed | 24 hours |
| Independent challenge member requires escalation | Board Chair | Next Board meeting, or earlier if the member requests |

## 10. How items enter the decision agenda

| Item | Entry trigger | Who brings it | What the Group does |
|---|---|---|---|
| Risk acceptance above delegation | Any exposure above EUR 50,000, or any acceptance relying on an expired delegation. The Service Desk blocks such acceptances by the operations manager (RFC-P2-0002 rule test: EUR 420,000 blocked) | Head of Information Security | Confirms the CEO decision under D03 was taken and recorded; recommends Board review if above appetite |
| High-risk changes | Every high-risk or emergency change approved in the period, and any approved without a change board decision | IT Director | Reviews the change board record; any change without a board decision becomes a finding |
| Release stop | Any release stopped or overridden under D06 | Head of Information Security | Reviews the stop, any CEO override and the linked D03 acceptance |
| Customer-data incident escalation | Any incident in the customer-data category | Head of Information Security | Reviews CEO escalation time and the customer-notification outcome against the 24-hour deadline |

## 11. Oversight information and thresholds

Management provides the following to every quarterly meeting. Each measure has a threshold that triggers escalation.

| Measure | Source | Threshold for escalation |
|---|---|---|
| Effective Domain Admin accounts not approved under D08 (nested groups expanded) | Privileged membership evidence export | Any (target 0) |
| High-risk changes approved without a change board decision or by their requester | Change records export | Any (target 0) |
| Risk acceptances above EUR 50,000 without a recorded CEO decision | Exception register | Any (target 0) |
| Customer-data incidents: hours from detection to CEO escalation | Incident event history | Above 4 hours |
| Customer-data incidents: hours from detection to customer notice | Incident event history | Above 24 hours |
| Group directions overdue | Action register | Any direction missed twice |
| Break-glass account `bg-admin-01` nightly test | Service Desk | Any failure |
| Group meetings held with quorum | Minutes | Fewer than 2 of 3 in a quarter |

## 12. Review

The Group reviews this charter annually and after any material incident. Amendments take effect only when approved by the Board of Directors.

---

## Worked example A: risk acceptance beyond delegation (the EUR 420,000 case)

**The real record.** On 16 October 2026 at 09:00 (+0200), a regional operations manager e-mailed the COO accepting a **EUR 420,000** exposure for an untested recovery path, with "no board escalation" (`mail/risk_acceptance_420k.pdf`). The amount is above the EUR 50,000 operational ceiling in the delegation schedule (P2-D03). The board did not authorize manager-only acceptance of high material risks (P2-D06). This is `gaps.csv` GAP-07.

**How the same decision runs under this charter**

| Role | Who | Basis |
|---|---|---|
| Deciding authority | **CEO (Marten Vos)** | `rights.md` D03; P2-D03; live mapping DR-D03-Accountable = Role-CEO (RFC-P2-0002) |
| Operational executor | **Business risk owner** (regional operations), who applies and monitors the treatment | `rights.md` D03 |
| Proposer | Head of Information Security, with risk assessment and treatment options | `rights.md` D03 |
| Consulted | CFO, General Counsel | `rights.md` D03 |
| Oversight | Security steering group confirms the right authority decided (s.3, s.10) | this charter |

| Step | What happens | Auditable evidence |
|---|---|---|
| 1 | The manager tries to record the EUR 420,000 acceptance in the Service Desk | **Blocked.** RFC-P2-0002 rule test: "EUR 420,000 risk accepted by an operations manager: blocked (expected blocked)" |
| 2 | Head of IS sends the risk, options and expiry to the CEO | Risk register entry, status "pending CEO decision" |
| 3 | CEO accepts with a treatment plan and expiry, rejects it, or refers it to the Board if above appetite | CEO decision in the exception register (s.7) with approver, amount, rationale and expiry |
| 4 | Business risk owner applies the treatment | Action in the Group action register |
| 5 | The Group confirms at its next quorate meeting that D03 was followed | Group minute citing the register entry |

**Direction to action:** the Group directs that every acceptance above EUR 50,000 carries a CEO decision. The October 2026 acceptance is **not** validated retroactively (s.5) and must be re-decided through steps 2 to 5.

## Worked example B: stopping a release with an open critical finding (REL-2026-044)

**The real record.** Release **REL-2026-044** (transport management system, 19 December 2026) went live with a critical security finding still open. It proceeded because the change workflow had no explicitly empowered role with authority to stop it; operations approved the timeline, and no executive risk waiver was recorded (P2-D11). The organisation chart confirms that no charter resolved disputes between business delivery and security release gates (P2-D02). This is `gaps.csv` GAP-10.

**How the same release runs under this charter**

| Role | Who | Basis |
|---|---|---|
| Deciding authority | **Head of Information Security (Nadia Hartmann)** | `rights.md` D06; live mapping DR-D06-Accountable = Role-HeadOfIS (RFC-P2-0002) |
| Operational executor | **IT Director (Paolo Ricci)**, who halts the deployment | `rights.md` D06; JD03 |
| Proposer | Release manager, who reports the open critical finding | `rights.md` D06 |
| Override | Only the CEO, under D12, and only with a recorded D03 risk acceptance | s.9 of this charter |

| Step | What happens | Auditable evidence |
|---|---|---|
| 1 | The release manager logs the open critical finding against REL-2026-044 before go-live | The release record (P2-D11 documents the finding as open at release) |
| 2 | Head of IS decides to stop the release | Release-stop decision on the change record: finding, decision time, decision-maker. The authority to decide is live: DR-D06-Accountable = Role-HeadOfIS (RFC-P2-0002) |
| 3 | The IT Director halts the deployment | Change record status "stopped". A high-risk change cannot proceed without a change board decision: RFC-P2-0002 rule test "high-risk change approved by its own requester, no change board: blocked" |
| 4 | If the COO objects, the objection goes to the CEO under D12 | D12 decision record (s.9) |
| 5 | The CEO upholds the stop, or overrides it only with a D03 acceptance | D12 record and, if overridden, a D03 entry in the exception register |
| 6 | The Group reviews the stop at its next meeting | Group minute citing the finding, the stop decision and any D12/D03 record |

**Direction to action:** the Group directs that no release with an open critical finding proceeds without a recorded D06 decision. The IT Director reports every stopped or overridden release in the quarterly oversight pack (s.11).

**Evidence trail an auditor can follow:** P2-D11 (what happened to REL-2026-044 without this charter) → `gaps.csv` GAP-10 → `rights.md` D06 → RFC-P2-0002 (D06 authority and change-board rule applied in the Service Desk) → the release-stop and Group records required by this charter for every future release.
