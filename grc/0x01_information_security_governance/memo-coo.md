# Memo

**To:** Jonas Becker, COO
**From:** GRC Lead, on behalf of Nadia Hartmann, Head of Information Security
**Date:** January 2027
**Subject:** What the weekly operations meeting does well, and what it cannot decide

---

## 1. What the operations meeting does well

You are right that the weekly operations meeting already makes decisions every week, and most of them are good ones. The change records support this. Of the 150 production changes between July and December 2026 (`EVR-P2-0003`), 148 have a separate approver, and 16 of the 18 high-risk changes carry a change board decision recorded one hour before approval. The one emergency change, CHG-2026-088, was approved retrospectively by a different person within 22 hours. Your own meeting notes show the same strength: approving loading-dock overtime, ordering replacement scanners and scheduling the night transport release window (P2-D05, extracts 1 and 4) are exactly the decisions an operations meeting should take. That is a working routine for scheduling, coordination and delivery, and the charter does not replace it.

## 2. Where it does not reach

The same records show three places where a decision had no owner with the authority to take it:

1. **High-risk changes approved by their own requester.** CHG-2026-118 was requested and approved by the same person three minutes later, with no change board decision (`EVR-P2-0003`; walkthrough `EVR-P2-0004`). CHG-2026-144 shows the same pattern. Nothing in the meeting's routine caught either one.
2. **A customer-data incident that never reached the right person in time.** INC-2026-027 was categorised as customer data from its first event on 1 November 2026. Every event for nine days was routed to operations; the CEO was notified on 10 November, 216 hours after detection, and the history contains no customer-notification event (`EVR-P2-0005`). Halden's schedule requires notice within 24 hours. The ticket was handled, but nobody with authority to notify a customer owned the deadline.
3. **Privileged access nobody had approved.** On 8 January 2027, three Norvik IT Services accounts held Domain Admin rights, two of them through a nested group that the usual direct-member view does not show (`EVR-P2-0001` compared with `EVR-P2-0002`).

Two further problems come from the P2 document pack rather than from a portal export, so I treat them as supporting context, not as proof. First, the 2026 acceptances of EUR 180,000 and EUR 420,000 exposures were made by operations managers above the EUR 50,000 ceiling (mail of 22 September and 16 October 2026; P2-D03; `gaps.csv` GAP-06, GAP-07). You yourself replied on 16 October that it should first be clarified where that decision belongs. Second, the steering group met once in six scheduled sessions, without quorum (calendar STEER-2026-01 to -06 and P2-D04; `gaps.csv` GAP-09).

The same notes also show where the meeting went beyond its authority: it decided to accept a seven-figure annual cyber exposure without executive acceptance, and instructed IT to stop independent security reporting to the CEO (P2-D05, extracts 2 and 3). Your job description is clear that the COO has no unilateral authority to waive board risk standards (JD06). And on 19 December 2026, release REL-2026-044 shipped with a critical finding open because no role was empowered to stop it (P2-D11).

None of these is a failure of effort by your team. They are decisions that an operations meeting is not entitled to take: accepting material risk, overriding a release stop, granting standing privilege to a supplier, or deciding whether to notify a customer.

## 2a. What each piece of evidence proves, and what it does not

| Evidence ID | Source | What it establishes | What it does not establish |
|---|---|---|---|
| `EVR-P2-0003` | Service Desk change records, 150 changes, July to December 2026, with approval and board-decision timestamps | 148 of 150 changes had a separate approver. CHG-2026-118 and CHG-2026-144 (high risk) were approved by their own requester with no change board decision. CHG-2026-088 was a permitted emergency retrospective approval | That either self-approved change caused harm, or why the requester approved it |
| `EVR-P2-0004` | Approval walkthrough of CHG-2026-118 | The recorded path: requested by CV0119 at 08:00Z, approved by CV0119 at 08:03Z, "no change board decision recorded", status approved | Who CV0119 is, or whether the operations meeting discussed the change |
| `EVR-P2-0005` | Full event history of INC-2026-027 (14 events) | Detection on 2026-11-01 (E01), CEO notified on 2026-11-10 (E14), 216 hours later. Events E01 to E13 were sent only to operations. There is no customer-notification event | When the customer was actually affected, or whether Halden learned of it by another route. A ticket summary alone could not show this delay |
| `EVR-P2-0001` / `EVR-P2-0002` | Domain Admins as of 2027-01-08: direct members / effective members with nested groups expanded | Three Norvik accounts held Domain Admin rights, two of them only through `Norvik-Support`, which the direct view does not show | That any Norvik account was used or misused |

**Evidence used for this argument:** two independent Corvant sources, each cited with its limits above:
1. the Service Desk **change approval trace**: `EVR-P2-0003`, with the walkthrough `EVR-P2-0004`;
2. the Service Desk **incident event history**: `EVR-P2-0005`.

These are supported by the directory export `EVR-P2-0002` and by the steering group quorum record (calendar STEER-2026-01 to -06, P2-D04). No external case is used as evidence of how Corvant behaves.

## 3. The additional authority you asked about

You asked what extra authority the charter creates. Its mandate comes from the Board: on 20 November 2026 the Board asked for a Security Governance Charter with decision rights, escalation, quorum, regular monitoring and authorities by the **March 2027 board meeting** (P2-D06). The charter creates no new power for itself. It makes the Board's existing authority explicit and enforceable:

- The decision-rights model (`rights.md`) names one accountable authority for each of twelve decisions. It is applied in the Service Desk (RFC-P2-0002): an operations manager can no longer accept a EUR 420,000 risk, and a requester can no longer approve their own high-risk change. Both were tested and blocked.
- The Security Steering Group does not run operations. It checks that these decisions were taken by the right person, issues directions with owners and deadlines, and escalates to the CEO or Board when quorum fails or a direction is missed twice.

## 4. Division of work

| The operations meeting continues to decide | Elevated outside the operations meeting | Accountable authority (`rights.md`) |
|---|---|---|
| Routine patches as standard changes (D07) | Risk acceptance above EUR 50,000 (D03) | CEO |
| Risk acceptance up to EUR 50,000 under a current written delegation (D04) | High-risk and emergency changes (D05) | Change board |
| Incident triage and coordination | Release stop for an open critical finding (D06) | Head of Information Security |
| Release scheduling and delivery priorities | Supplier privileged access renewal (D08) | Head of Information Security |
| Staffing logistics within budget (with Head of IS, D11) | Customer-data incident notification trigger (D09) | Head of Information Security, with CEO escalation within 4 hours |
| | Quarterly risk reporting direction (D10) | Security Steering Group |
| | Unresolved disagreement between executives (D12) | CEO |

## 5. How the two meetings connect

1. **Upward.** When an item on the operations agenda meets an entry trigger (above EUR 50,000, high-risk change without a change board decision, critical finding at release, customer-data incident, supplier privileged access), the operations meeting records it and the secretary adds it to the Group's next agenda within two business days. Urgent items go to the named authority directly; they do not wait for a meeting.
2. **Downward.** Group directions come back to the operations meeting as actions with one owner and a deadline, in a single shared action register.
3. **Evidence, not slides.** Actions close on a primary record: an RFC ID, an evidence export ID or a test result.
4. **You remain a voting member of the Group**, so operational context is present when these decisions are reviewed.

## 6. A test you can hold us to

Three months after the Board adopts the charter, request a fresh change-records export from the Service Desk for that period. **If it shows even one high-risk change approved by its own requester or without a change board decision, the charter has not achieved anything and you should say so to the Board.**
