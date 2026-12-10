# 0x01 Information Security Governance: Corvant Logistics (P2)

GRC lead engagement for Corvant Logistics (`corvant.local`). The work tests Corvant's documented decision rights against the live directory and Service Desk, applies a corrected decision-rights model, makes customer-data escalation operate, and removes unapproved supplier privilege while preserving break-glass access.

All operational evidence comes from the Service Desk Portal on `CORVANT-SRV01` (`http://localhost:8080`). The documents in the P2 pack are treated as claims to test, not as answers.

## Evidence and change references

| ID | Source | Scope | Used in |
|---|---|---|---|
| EVR-P2-0001 | Directory: privileged group membership | Domain Admins, direct members only, as of 2027-01-08 (7 rows) | gaps.csv, audit.txt |
| EVR-P2-0002 | Directory: privileged group membership | Domain Admins, effective membership with nested groups expanded, as of 2027-01-08 (8 accounts, 3 Norvik) | gaps.csv, rights.md, memo-coo.md, audit.txt, 2-flags.txt |
| EVR-P2-0003 | Service desk: change records | 150 changes, July to December 2026, with risk tier, requester, approver, approval and board decision timestamps | gaps.csv, rights.md, memo-coo.md, audit.txt |
| EVR-P2-0004 | Service desk: change approval walkthrough | Replay of CHG-2026-118 | gaps.csv, memo-coo.md, audit.txt |
| EVR-P2-0005 | Service desk: incident record | INC-2026-027, full event history (14 events) | gaps.csv, memo-coo.md, escalation.drawio |
| RFC-P2-0002 | Change: Apply rights.md | Decision-rights role groups and approval rules; approved by CEO; APPLIED | rights.md, 3-flags.txt |
| RFC-P2-0008 | Change: Customer-data incident escalation rule | Approved by Head of IS; APPLIED 2026-12-10T07:48:25Z; test incident TST-0001 reached Head of IS (level 2), CEO escalation at T0+4h, customer-notification workflow opened due T0+24h; highest level 3 | escalation.drawio, 6-flags.txt |
| RFC-P2-0006 | Change: Remove accounts from privileged groups | Removed norvik-admin-1, Norvik-Support nesting and its two members; approved by Head of IS; APPLIED; 5 effective Domain Admins; bg-admin-01 test passed | gaps.csv, audit.txt, 7-flags.txt |

## Files

| File | Task | Description | Evidence behind it |
|---|---|---|---|
| `instinct.md` | 0 | First view of who should decide eight security decisions, written before looking at any evidence, plus how it differs from the P1 `governance.drawio` | None by design |
| `gaps.csv` | 2 | Governance gap catalogue: each finding states the rule, the observed practice, the evidence ID, the affected decision, the accountable authority and the correction. Factual gaps (`gap`), cleared legitimate exceptions (`cleared_exception`: bg-admin-01, CHG-2026-088) and improvement suggestions (`improvement`) are kept separate | EVR-P2-0001 to EVR-P2-0005, RFC-P2-0006, P2 document pack |
| `2-flags.txt` | 2 | Check my lab token for "Completeness: Domain Admins" | EVR-P2-0002 |
| `rights.md` | 3 | Twelve-decision rights model (D01 to D12) with one accountable authority per decision, rationale, and verified live state | EVR-P2-0002, EVR-P2-0003, RFC-P2-0002 |
| `3-flags.txt` | 3 | Check my lab token for "State: rights applied" | RFC-P2-0002 |
| `charter.md` | 5 | Board-ready Security Steering Group charter: mandate, reserved and delegated decisions, membership, quorum, records, escalation when quorum fails, oversight thresholds, two worked examples | rights.md, gaps.csv GAP-06, GAP-07, GAP-09 |
| `escalation.drawio` | 6 | Editable decision flow (includes an Implementation evidence box citing RFC-P2-0008 and test TST-0001; the RFC referenced the earlier version sha256 c9ce750f...0479, before that box was added) for customer-data incidents: conditions and actions with owners, CEO escalation within 4 hours, separate 24-hour customer notification, reclassification branch, retained evidence | EVR-P2-0005, RFC-P2-0008 |
| `6-flags.txt` | 6 | Check my lab token for "State: escalation live" | RFC-P2-0008, test incident TST-0001 |
| `7-flags.txt` | 7 | Check my lab token for "State: remediation done" | RFC-P2-0006 |
| `memo-coo.md` | 8 | Reply to the COO: what the operations meeting does well, what it cannot decide, the division of work, the interface and a measurable three-month test | EVR-P2-0001 to EVR-P2-0005 |
| `transfer.md` | 9 | Decision-rights method applied to Kessler Gears | Transfer pack K01 to K03 |
| `audit.txt` | 10 | Prepared answers for the Halden audit interview: one allocation (D05) and one gap (GAP-02) | EVR-P2-0001 to EVR-P2-0004, RFC-P2-0002, RFC-P2-0006 |
