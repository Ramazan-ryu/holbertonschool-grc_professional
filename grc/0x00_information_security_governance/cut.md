# The Cut — definitive year-one funding decision (€760,000 ceiling)

Source of the ceiling: CFO Clara Lindgren, 5 Nov 2026 (Message-ID `cfo-cut-20261105@corvant.example`): "I can support no more than €760,000 for year one." The CFO also asks to show what is not funded, who accepts each retained exposure, and where contractual commitments will be met, and not to assume an unfunded prerequisite has been delivered. Facts in the directory and Halden's deadline do not change.

## 1. Selected (funded) initiatives

| ID | Title | Cost (€) | Depends on | Outcome | Obligation | Owner |
|---|---|---|---|---|---|---|
| CV-I03 | Identity application population inventory | 55,000 | — | Scope register for warehouse and office accounts | H1 | IT Director |
| CV-I01 | Customer identity MFA rollout | 130,000 | CV-I03 (funded) | Coverage and registrations by operational OU | H1 | Head of IS |
| CV-I04 | Privileged identity normalization | 115,000 | — | Named operators and nested rights clean-up | H2, H3 | IT Director |
| CV-I02 | Quarterly access recertification | 95,000 | CV-I04 (funded) | Tracked owner attestations and exception closure | H2 | IT Director |
| CV-I05 | Supplier access governance | 85,000 | CV-I04 (funded) | Named supplier owners and restricted accounts | H3 | Head of IS |
| CV-I06 | Incident reporting and exercise | 90,000 | — | Customer notification runbook and test | H4 | General Counsel |
| CV-I07 | Security steering and board oversight | 70,000 | — | Quarterly board reporting and decision log | Programme | CEO |
| CV-I08 | Warehouse account attribution | 80,000 | CV-I03 (funded) | Replace shared operational patterns | Programme | COO |

## 2. Arithmetic

- Binding chain: 55,000 + 130,000 + 115,000 + 95,000 + 85,000 + 90,000 = **€570,000**
- Programme: 70,000 + 80,000 = **€150,000**
- **Grand total: €720,000 ≤ €760,000.** €40,000 is not allocated; no remaining initiative fits within it.
- Dependency closure: CV-I01 → CV-I03, CV-I02 → CV-I04, CV-I05 → CV-I04, CV-I08 → CV-I03. All prerequisites are funded; CV-I03 and CV-I04 are each counted once.

## 3. Halden traceability (P1-D02, Annex A — all due 30 December 2026)

Each binding action is mapped to a proposed, funded work path with its full prerequisite chain. Funding is not delivery: none of H1–H4 is fulfilled yet. None is deferred, and the budget cut is not used as an exception.

| ID | Binding action | Funded path (prerequisite → control) | Cost of path (€) | Accountable owner | Evidence Halden receives by 30 Dec 2026 | Status |
|---|---|---|---|---|---|---|
| H1 | MFA for all human access incl. warehouse supervisors | CV-I03 → CV-I01 | 55,000 + 130,000 | Head of IS | IdP population export and completed registration record incl. all OUs | Funded; planned delivery by 30 Dec 2026; not yet delivered |
| H2 | Review all effective privileged accounts incl. nested and shared; named approvals | CV-I04 → CV-I02 | 115,000 + 95,000 | IT Director | Effective privilege export and named owner approvals / recertification | Funded; planned delivery by 30 Dec 2026; not yet delivered |
| H3 | Supplier privileged access under named sponsorship, scope, expiry | CV-I04 (shared, counted once) → CV-I05 | 85,000 | Head of IS | Supplier access register and approved entitlements for the Arkwell accounts | Funded; planned delivery by 30 Dec 2026; not yet delivered |
| H4 | Customer-data incident escalation, 24-hour notice route | CV-I06 | 90,000 | General Counsel | Approved playbook and witnessed test record | Funded; planned delivery by 30 Dec 2026; not yet delivered |

Shared prerequisite: CV-I04 is reused by the H2 and H3 paths and is counted once in the total (section 2).

H1 supporting work: in `data/initiatives.csv` the H1 dependency is CV-I01 → CV-I03. Because warehouse supervisors use shared scanners (P1-D09), H1 evidence for the warehouse population may also need CV-I08 (Warehouse account attribution, programme item, €80,000). CV-I08 is therefore **also funded**, and its own prerequisite CV-I03 is funded, so the H1 path is covered in either case.

Planned milestones (proposed, not yet delivered): prerequisites CV-I03 and CV-I04 start after the 20 November 2026 board meeting; CV-I01, CV-I02 and CV-I05 follow once their prerequisite is in place; the Head of IS will assemble the acceptance evidence for H1–H4 and send it to Halden by 30 December 2026. Until Halden receives that evidence, no obligation is reported as met.

## 4. All twelve initiatives — status

| ID | Status | Cost (€) |
|---|---|---|
| CV-I01 | Selected | 130,000 |
| CV-I02 | Selected | 95,000 |
| CV-I03 | Selected | 55,000 |
| CV-I04 | Selected | 115,000 |
| CV-I05 | Selected | 85,000 |
| CV-I06 | Selected | 90,000 |
| CV-I07 | Selected | 70,000 |
| CV-I08 | Selected | 80,000 |
| CV-I09 | Deferred | 105,000 |
| CV-I10 | Deferred | 110,000 |
| CV-I11 | Deferred | 65,000 |
| CV-I12 | Deferred | 75,000 |

Selected total €720,000; deferred total €355,000; all twelve = €1,075,000.

## 5. Deferrals

**Decision path for every deferral.** Rule (P1-D12): a significant deferral is accepted by an executive within that role's authority, with documented exposure and a follow-up review date. A technical team cannot accept material retained exposure (P1-D08), so the Head of IS and IT Director only report. The CEO is the accountable decision role because D12 gives the CEO coordination of executive commitments. **Authority caveat:** D12 sets no monetary or risk-level limit for the CEO, and the board retains oversight of security strategy; each CEO acceptance is therefore conditional on board confirmation on 20 November 2026. If the board does not confirm, the item returns to the CFO for a funding decision. None of the deferred items is a Halden obligation (H1–H4 are funded in section 3).

**CV-I09 — Backup recovery validation (€105,000), deferred**
- Accountable decision role: CEO, within executive-coordination authority (D12), subject to board confirmation on 20 Nov 2026. IT Director reports; does not accept.
- Retained exposure: Corvant's delivery-dispatch and warehouse systems have no tested restore in year one, so after an outage like COR-INC-080 (P1-D06) Corvant cannot tell customers, including Halden, when deliveries would resume.
- Interim measure: IT Director documents the manual dispatch procedure used in COR-INC-080.
- Review: 30 June 2027, or earlier after any outage longer than one working day.

**CV-I10 — Vulnerability reporting and remediation (€110,000), deferred**
- Accountable decision role: CEO, within executive-coordination authority (D12), subject to board confirmation on 20 Nov 2026. IT Director reports; does not accept.
- Retained exposure: Until 30 June 2027, missing patches on servers and endpoints outside the current report scope may go undetected, because no population-aware monthly patch report exists.
- Interim measure: IT Director reports critical vendor advisories to the CV-I07 steering group monthly.
- Review: 30 June 2027.

**CV-I11 — Awareness behaviour programme (€65,000), deferred**
- Accountable decision role: CEO, within executive-coordination authority (D12), subject to board confirmation on 20 Nov 2026. Head of IS monitors; does not accept.
- Retained exposure: Office and warehouse staff receive no targeted phishing training in year one, so stolen-password attacks against warehouse supervisors, the group with the lowest MFA registration, remain more likely and their reporting rate stays unmeasured.
- Interim measure: Head of IS reports phishing incidents by OU in the CV-I07 quarterly report.
- Review: 30 June 2027.

**CV-I12 — External assurance review (€75,000), deferred**
- Accountable decision role: CEO proposes; the board confirms explicitly on 20 Nov 2026, because the board retains oversight of security strategy (D12). Head of IS reports; does not accept.
- Retained exposure: For year one, the H1–H4 evidence sent to Halden and the board will be internally produced only, with no independent opinion, which leaves open the evidence limitation internal audit raised in P1-D05.
- Interim measure: internal audit samples the H1–H4 evidence packs before they are sent to Halden.
- Review: after the first two CV-I07 quarterly board reports.

## 6. Change from `bet.md`

| ID | Bet (€950k) | Cut (€760k) | Why | Consequence |
|---|---|---|---|---|
| CV-I10 | Selected | Deferred | Ceiling −€190k; not contractual; smallest link to verified H1–H3 gaps | Exposure in section 5; patch reporting stays incomplete |
| CV-I12 | Selected | Deferred | Cannot fit with CV-I07 under the ceiling; programme item | No independent assurance in year one |
| CV-I09, CV-I11 | Deferred | Deferred | Unchanged | Unchanged |
| Binding chain CV-I01–I06 (H1–H4) | Selected | Selected | Binding; not reduced by the cut | — |

**Comparison with the bet.**
- Original planning envelope: €950,000 (CFO thread, 2 Nov 2026). Original bet's selected total: **€905,000** (`bet.md`).
- Revised ceiling: €760,000 (CFO, 5 Nov 2026). Revised selected total: **€720,000**.
- Change in selected spend: €905,000 − €720,000 = **−€185,000** (CV-I10 €110,000 + CV-I12 €75,000 deferred).
- No binding action was removed or relabelled as optional.

## 7. Escalation triggers

These are conditions for escalation. All four Halden actions have a funded, proposed path in section 3; none is yet delivered.

1. **H1–H4 delivery date.** If any evidence pack is at risk of missing 30 December 2026, the accountable owner escalates within two working days to the CEO and General Counsel (contract interpretation, P1-D12), who inform Halden in writing before the deadline. The obligation stays binding; it is not relabelled as optional (P1-D02).
2. **Warehouse sign-in (H1).** If shared scanners stop warehouse supervisors registering MFA under CV-I01 by 15 December 2026, the COO escalates to the CEO; CV-I08 is the supporting fix. H1 is reported as not yet met until the full-population registration evidence exists.
3. **COO authority.** The COO owns CV-I08 in the register but is not named in P1-D12; the CEO confirms the COO's delegated authority at the 20 November 2026 board meeting.
4. **Unallocated €40,000.** The CFO (certifies affordability, P1-D12) decides whether it is held as contingency for H1–H4 delivery or returned.
