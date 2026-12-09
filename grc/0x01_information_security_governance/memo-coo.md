# Memo

**To:** Jonas Becker, COO
**From:** GRC Lead, on behalf of Nadia Hartmann, Head of Information Security
**Date:** January 2027
**Subject:** What the weekly operations meeting does well, and what it cannot decide

---

## 1. What the operations meeting does well

You are right that the weekly operations meeting already makes decisions every week, and most of them are good ones. The change records support this. Of the 150 production changes between July and December 2026 (`EVR-P2-0003`), 148 have a separate approver, and 16 of the 18 high-risk changes carry a change board decision recorded one hour before approval. The one emergency change, CHG-2026-088, was approved retrospectively by a different person within 22 hours. That is a working routine for scheduling, coordination and delivery, and the charter does not replace it.

## 2. Where it does not reach

The same records show three places where a decision had no owner with the authority to take it:

1. **High-risk changes approved by their own requester.** CHG-2026-118 was requested and approved by the same person three minutes later, with no change board decision (`EVR-P2-0003`; walkthrough `EVR-P2-0004`). CHG-2026-144 shows the same pattern. Nothing in the meeting's routine caught either one.
2. **A customer-data incident that never reached the right person in time.** INC-2026-027 was categorised as customer data from its first event on 1 November 2026. Every event for nine days was routed to operations; the CEO was notified on 10 November, 216 hours after detection, and the history contains no customer-notification event (`EVR-P2-0005`). Halden's schedule requires notice within 24 hours. The ticket was handled, but nobody with authority to notify a customer owned the deadline.
3. **Privileged access nobody had approved.** On 8 January 2027, three Norvik IT Services accounts held Domain Admin rights, two of them through a nested group that the usual direct-member view does not show (`EVR-P2-0001` compared with `EVR-P2-0002`).

The 2026 acceptances of EUR 180,000 and EUR 420,000 exposures follow the same pattern: they were accepted outside delegated authority (`gaps.csv` GAP-06, GAP-07). Meanwhile the existing steering group met once in six scheduled sessions, without quorum (`gaps.csv` GAP-09), so it could not fill these gaps either.

None of these is a failure of effort by your team. They are decisions that an operations meeting is not entitled to take: accepting material risk, overriding a release stop, granting standing privilege to a supplier, or deciding whether to notify a customer.

## 3. The additional authority you asked about

You asked what extra authority the charter creates. It creates none for itself. It makes **existing** authority explicit and enforceable:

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

