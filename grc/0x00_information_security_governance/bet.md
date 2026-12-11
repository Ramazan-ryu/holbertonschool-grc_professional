# The Bet — year-one programme at the €950,000 envelope

This records the plan Corvant would make with the €950,000 planning envelope discussed before the CFO's message (CFO thread, 2 Nov 2026). It is a proposal, not approved funding. The revised plan is in `cut.md`.

## 1. Year-one strategic outcomes

1. **Keep Halden as a customer** by delivering dated acceptance evidence for all four Annex A actions (H1–H4) by **30 December 2026**.
2. **Every human sign-in to business applications uses MFA**, including warehouse supervisors, without breaking shift operations.
3. **Every powerful account has a named, accountable person**, including supplier and shared accounts, and is reviewed on a recorded cycle.
4. **Customer-data incidents reach Halden within 24 hours** through a tested route.
5. **The board can see progress and residual exposure each quarter**, not only approve a plan.

## 2. Halden's four binding actions (source: P1-D02, Annex A; deadline 30 Dec 2026)

| ID | Action | Funded by | Deadline |
|---|---|---|---|
| H1 | MFA for all human access, incl. warehouse supervisors | CV-I01, prerequisite CV-I03 | 30 Dec 2026 |
| H2 | Review all effective privileged accounts, incl. nested and shared, with named approvals | CV-I02, prerequisite CV-I04 | 30 Dec 2026 |
| H3 | Supplier privileged access under named sponsorship, scope, expiry | CV-I05, prerequisite CV-I04 | 30 Dec 2026 |
| H4 | Incident escalation and 24-hour notification route, tested | CV-I06 | 30 Dec 2026 |

## 3. Selected initiatives (source: `data/initiatives.csv`, P1-D11)

| Seq | ID | Title | Cost (€) | Depends on | Addresses | Proposed owner |
|---|---|---|---|---|---|---|
| 1 | CV-I03 | Identity application population inventory | 55,000 | — | H1 (prerequisite) | IT Director |
| 1 | CV-I04 | Privileged identity normalization | 115,000 | — | H2, H3 (prerequisite) | IT Director |
| 1 | CV-I06 | Incident reporting and exercise | 90,000 | — | H4 | General Counsel |
| 1 | CV-I07 | Security steering and board oversight | 70,000 | — | Programme | CEO |
| 2 | CV-I01 | Customer identity MFA rollout | 130,000 | CV-I03 | H1 | Head of IS |
| 2 | CV-I02 | Quarterly access recertification | 95,000 | CV-I04 | H2 | IT Director |
| 2 | CV-I05 | Supplier access governance | 85,000 | CV-I04 | H3 | Head of IS |
| 2 | CV-I08 | Warehouse account attribution | 80,000 | CV-I03 | Programme | COO |
| 2 | CV-I10 | Vulnerability reporting and remediation | 110,000 | — | Programme | IT Director |
| 3 | CV-I12 | External assurance review | 75,000 | CV-I07 | Programme | Head of IS |

**Arithmetic.** Binding chain: 55 + 115 + 90 + 130 + 95 + 85 = **€570,000**. Programme items: 70 + 80 + 110 + 75 = €335,000. **Total: €905,000** (≤ €950,000; €45,000 unallocated). CV-I04 is a prerequisite of both CV-I02 and CV-I05 and is counted once. Every selected item's prerequisite is selected.

**Sequencing.** Prerequisites first (CV-I03, CV-I04), then the controls that depend on them (CV-I01, CV-I02, CV-I05, CV-I08); CV-I12 only after CV-I07 is running.

## 4. Why these choices

- H1–H4 are binding and their full dependency chains are funded (P1-D02).
- CV-I01 + CV-I03 address the verified MFA gap (51/60; warehouse 4/10, EVR-P1-0019).
- CV-I04 + CV-I02 + CV-I05 address the effective privileged population, including the Arkwell partner and shared accounts (EVR-P1-0021), and the absence of recorded reviews (EVR-P1-0022).
- CV-I08 removes shared operational sign-in patterns in the warehouse (P1-D09; COR-INC-073 "no attributable individual").
- CV-I07 gives the board the quarterly reporting P1-D10 asks for; CV-I12 gives Halden and the board independent verification instead of a narrative (P1-D01).
- CV-I10 addresses patch reporting by population.

## 5. Alternatives not selected

| ID | Title | Cost (€) | Reason | Type |
|---|---|---|---|---|
| CV-I09 | Backup recovery validation | 105,000 | Lower link to verified gaps and to Halden; does not fit in the remaining €45,000 | Acceptable deferral (programme) |
| CV-I11 | Awareness behaviour programme | 65,000 | Behaviour change does not close the verified identity gaps; does not fit in €45,000 | Acceptable deferral (programme) |

No H1–H4 item is deferred. Deferring any of CV-I01–I06 would be a contractual non-compliance issue to escalate to the CEO and General Counsel, not a voluntary deferral.

## 6. How the board monitors execution

Reported quarterly by the CEO through CV-I07 (decision log), with escalation to the board on any red item:

- **H1–H4 status** against 30 Dec 2026: evidence received / accepted by Halden.
- **MFA coverage by OU** (full population, not headline): target 100% of in-scope human accounts.
- **Effective privileged identities** by type (employee, partner, shared): each with named owner and approval.
- **Access-review completion** and overdue exceptions.
- **Spend against the approved envelope** and dependency milestones.
- **Residual exposure** of each deferral, with owner and review date.
