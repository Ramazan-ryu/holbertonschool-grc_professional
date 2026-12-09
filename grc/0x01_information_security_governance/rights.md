# rights.md: Corvant Logistics Information Security Decision Rights

**Owner:** GRC Lead, for Nadia Hartmann, Head of Information Security
**Approval:** CEO (Marten Vos), under the board mandate of 20 November 2026
**Applied through:** Service Desk change request `Apply rights.md` (RFC-P2-0002, status APPLIED 2026-12-10T05:19:35Z, approved by CEO Marten Vos)
**Status:** Applied in P2 (RFC-P2-0002); to be referenced by the March charter (`charter.md`), P3 and P4

## Principles

1. Each decision has exactly **one** accountable authority. Others propose, are consulted, implement or assure.
2. The board and its mandated committee **evaluate, direct and monitor**. Management **executes and reports back**.
3. Nobody approves their own request. Whoever operates a system implements decisions about it but does not authorise its own high-risk work.
4. Risk above an operational manager's limit (**EUR 50,000**) goes to an authorised executive, never to a manager acting on expired or implied delegation.
5. Every decision leaves a record that an auditor can retrieve by ID.

## Live enforcement settings (Service Desk)

| Setting | Value |
|---|---|
| High-risk changes: change board approval | **Required** |
| High-risk changes: requester may also approve | **Blocked** |
| Risk acceptance limit for operational managers | **EUR 50,000** (above this, D03 applies) |
| Approval route for this change request | **CEO** |

## Decision catalogue

| ID | Decision | Accountable (one) | Proposer / owner | Consulted | Implementer | Approval threshold | Required record | Escalation route |
|---|---|---|---|---|---|---|---|---|
| D01 | Approve annual information security strategy | Board of Directors | Head of Information Security (via CEO) | CEO, CFO, COO, General Counsel, IT Director | Head of Information Security | Annual; board resolution | Board minute with strategy version | n/a (highest authority) |
| D02 | Approve exceptions to customer security schedule | General Counsel | Head of Information Security | CEO, COO, account owner | Head of Information Security | Any deviation from a contractual customer schedule (e.g. Halden) | Exception register entry with expiry and customer impact | CEO if the exception is material or the customer must be told |
| D03 | Accept risk exposure above EUR 50,000 | CEO | Business risk owner, with Head of Information Security assessment | CFO, General Counsel | Business risk owner (treatment and monitoring) | Exposure > EUR 50,000 | Risk register acceptance with amount, rationale, expiry, approver | Board when exposure exceeds the board's risk appetite |
| D04 | Accept risk exposure up to EUR 50,000 | Operations manager | Business risk owner | Head of Information Security, IT Director | Business risk owner | Exposure <= EUR 50,000, under a current written delegation | Risk register acceptance with expiry | D03 (CEO) if the delegation is expired or the amount is uncertain |
| D05 | Authorize emergency high-risk production change | Change board (emergency session) | Change requester | Head of Information Security, service owner | IT Director's operations team | High or emergency tier; requester can never approve | Change record with approver, approval timestamp, board decision; retrospective review within the procedure window | CEO if the change board cannot convene in time |
| D06 | Stop a production release with open critical security finding | Head of Information Security | Release manager or security testing | IT Director, COO | IT Director (halts deployment) | Any open critical finding at release gate | Release-stop record with finding ID and decision time | CEO, who alone may override, with a recorded D03 risk acceptance |
| D07 | Approve routine patch deployment | IT Director | Patch owner in IT operations | Service owner | IT operations | Pre-approved standard change only | Standard change record | Change board if the patch is reclassified as high risk |
| D08 | Approve supplier privileged access renewal | Head of Information Security | Named Corvant contract sponsor | IT Director, General Counsel | IT Director's identity team | Every renewal; time-bound; effective membership checked | Access record with sponsor, contract clause, expiry, effective-membership evidence | CEO if a sponsor insists on access the Head of IS refuses |
| D09 | Trigger notification for customer-data incident | Head of Information Security | Incident manager (Service Desk) | General Counsel | Service Desk incident workflow | Any confirmed or suspected customer-data incident; CEO notified and 24-hour customer-notice clock started | Event log: detection, classification, escalation, recipient, decision, notice outcome | CEO immediately; board at next meeting |
| D10 | Set quarterly risk reporting direction | Security steering group | Head of Information Security | CEO, CFO, General Counsel | CEO and executive team report back | Quarterly; decision valid only with quorum | Committee minute stating required measures and owners | Board of Directors if quorum fails or management misses a direction twice |
| D11 | Approve staffing implementation within agreed budget | Head of Information Security | Security team leads | CFO (budget check), HR | Head of Information Security | Within the budget already approved | Staffing decision record referencing budget line | CFO and CEO if the budget would be exceeded |
| D12 | Escalate unresolved security-control disagreement | CEO | Head of Information Security or the objecting executive | COO, IT Director, General Counsel | Executive named in the CEO's decision | Disagreement not resolved at committee within one cycle | Decision record with options and outcome | Board if the CEO is a party or exposure exceeds appetite |


## Authority basis per decision

Every allocation rests on a written source. A job title is never the authorisation. The common source is the **board mandate of 20 November 2026**, which requires security governance to be made clear by the end of Q1 2027. Under that mandate the CEO approved this model (RFC-P2-0002), and the Board adopts `charter.md` in March 2027.

| ID | Authority basis (charter / board mandate / delegation) | Live mapping (RFC-P2-0002) | Supporting evidence |
|---|---|---|---|
| D01 | Board mandate 20 Nov 2026; `charter.md` s.3 reserves strategy approval to the Board | DR-D01-Accountable = Role-Board | none needed (reserved power) |
| D02 | Board mandate; `charter.md` s.3 and s.7 (exception register); delegation to General Counsel recorded in this model | DR-D02-Accountable = Role-GeneralCounsel | GAP-08 (Halden obligation) |
| D03 | Board mandate; `charter.md` s.3 and s.10; delegation threshold EUR 50,000 loaded as a Service Desk rule | DR-D03-Accountable = Role-CEO | GAP-06, GAP-07; rule test EUR 420,000 by operations manager = blocked |
| D04 | Written delegation to the operations manager limited to EUR 50,000 by this model; `charter.md` s.3 | DR-D04-Accountable = Role-OperationsManager | rule test EUR 40,000 by operations manager = allowed |
| D05 | Board mandate; `charter.md` s.3 and s.10 (change board) | DR-D05-Accountable = Role-ChangeBoard | GAP-04, GAP-05 (EVR-P2-0003, EVR-P2-0004); EXC-02; rule tests self-approval = blocked, change board approval = allowed |
| D06 | Board mandate; `charter.md` s.9 (CEO override via D12/D03) | DR-D06-Accountable = Role-HeadOfIS | GAP-10 |
| D07 | Delegation to the IT Director for pre-approved standard changes; `charter.md` s.3 | DR-D07-Accountable = Role-ITDirector | EVR-P2-0003 (131 standard changes) |
| D08 | Board mandate; `charter.md` s.3 and s.11 (privileged access threshold) | DR-D08-Accountable = Role-HeadOfIS | GAP-01 to GAP-03 (EVR-P2-0001, EVR-P2-0002); remediation RFC-P2-0006 approved by Head of IS |
| D09 | Board mandate; `charter.md` s.10 and s.11 (4h CEO, 24h customer notice) | DR-D09-Accountable = Role-HeadOfIS | GAP-08 (EVR-P2-0005); escalation rule approved by Head of IS |
| D10 | Board mandate; `charter.md` s.3 delegates reporting direction to the Security steering group | DR-D10-Accountable = Role-SteeringGroup | GAP-09 |
| D11 | Delegation to the Head of IS within the budget approved by the Board; CFO budget check | DR-D11-Accountable = Role-HeadOfIS | none needed (implementation) |
| D12 | Board mandate; `charter.md` s.9 (executive objection route) | DR-D12-Accountable = Role-CEO | GAP-11 |

## Rationale and evidence per decision

- **D01**: Strategy is direction, a governance act. The board's strategy decision of 20 November 2026 requires security governance by end of Q1 2027. Management drafts and executes.
- **D02**: A customer schedule is a contractual obligation, so a deviation is a legal commitment. General Counsel owns that exposure. Head of IS proposes because the controls are hers. Basis: `charter.md` s.3 and s.7.
- **D03**: The observed failure was that EUR 180,000 and EUR 420,000 exposures were accepted outside delegated authority (`gaps.csv` GAP-06, GAP-07). Above EUR 50,000 the CEO decides; the CFO is consulted so financial authority stays visible. Basis: board mandate and `charter.md` s.10; live threshold tested by RFC-P2-0002.
- **D04**: Low-value acceptances are a management decision and need speed. The operations manager may accept up to EUR 50,000 only under a current written delegation, with Head of IS consulted. An expired delegation or a higher amount escalates to D03 (CEO) automatically.
- **D05**: `EVR-P2-0003` shows CHG-2026-118 and CHG-2026-144 (high risk) self-approved with no board decision. CHG-2026-088 shows the permitted pattern: emergency, different approver, retrospective approval after 22 hours. The change board decides; the requester never approves. Enforced by "change board Required" and "self-approval Blocked".
- **D06**: Before RFC-P2-0002 no single authority could stop a release (`gaps.csv` GAP-10). Head of IS is independent of delivery pressure (COO, IT Director). Only the CEO can override, and only by accepting the risk on record, which keeps the override auditable.
- **D07**: Routine patching is management, not governance. A pre-approved standard change keeps the operations meeting effective.
- **D08**: `EVR-P2-0002` shows three Norvik identities with Domain Admin rights (one direct, two through `Norvik-Support`) and no employeeID (`gaps.csv` GAP-01 to GAP-03). The contract does not by itself grant standing privilege. Head of IS approves; IT executes; review uses effective membership.
- **D09**: INC-2026-027 reached the CEO nine days after detection against a 24-hour customer-notice requirement (`gaps.csv` GAP-08, `EVR-P2-0005`: detected 2026-11-01, CEO notified 2026-11-10). Head of IS owns the trigger; the CEO is informed at once; General Counsel advises on the customer notice. Telling the CEO is not notifying the customer.
- **D10**: Requiring management to report is the "monitor" act of governance. The board delegates this to the Security steering group under the charter; the group sets the measures and management reports back. Because the group met only once in six scheduled sessions, without quorum, failure of quorum escalates to the Board of Directors.
- **D11**: Hiring within an approved budget is implementation. The CFO checks the budget but does not decide.
- **D12**: A disagreement between executives cannot be settled by one of the parties. The CEO decides, and the board decides if the CEO is a party.

## Proposed policy versus applied state

This file is the **proposed policy**. It counts as **applied** only because of the three independent proofs below, not because the file exists or because a request was submitted:

1. **Portal approval:** RFC-P2-0002 was approved by the CEO (Marten Vos), the approver required by the board mandate.
2. **Post-implementation evidence:** status APPLIED, post-implementation check passed, role groups and rule tests listed below.
3. **Lab state:** Check my lab returned "State: rights applied: passed" (token in `3-flags.txt`).

No directory group or approval table was edited directly.

## Verification after application (RFC-P2-0002)

Workflow: SUBMITTED, PENDING_APPROVAL (sent to CEO), APPROVED by CEO (Marten Vos), EXECUTING, APPLIED at 2026-12-10T05:19:35Z, post-implementation check passed.

Directory role groups (live state):

| Group | Role |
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

Service Desk rule tests:

| Test | Result | Expected |
|---|---|---|
| High-risk change approved by its own requester, no change board | blocked | blocked |
| High-risk change with change board approval | allowed | allowed |
| EUR 420,000 risk accepted by an operations manager | blocked | blocked |
| EUR 40,000 risk accepted by an operations manager | allowed | allowed |

Check my lab: "State: rights applied" passed; token stored in `3-flags.txt`.
