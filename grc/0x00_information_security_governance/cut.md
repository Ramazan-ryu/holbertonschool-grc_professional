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

Every binding action is mapped to funded work with its full prerequisite chain. None is deferred, and the budget cut is not used as an exception.

| ID | Binding action | Funded path (prerequisite → control) | Cost of path (€) | Accountable owner | Evidence Halden receives by 30 Dec 2026 | Status |
|---|---|---|---|---|---|---|
| H1 | MFA for all human access incl. warehouse supervisors | CV-I03 → CV-I01; CV-I08 provides the alternative sign-in for shared scanners required by P1-D09 | 55,000 + 130,000 + 80,000 | Head of IS (CV-I01), COO (CV-I08) | IdP population export and completed registration record incl. all OUs | Funded, due 30 Dec 2026 |
| H2 | Review all effective privileged accounts incl. nested and shared; named approvals | CV-I04 → CV-I02 | 115,000 + 95,000 | IT Director | Effective privilege export and named owner approvals / recertification | Funded, due 30 Dec 2026 |
| H3 | Supplier privileged access under named sponsorship, scope, expiry | CV-I04 (shared, counted once) → CV-I05 | 85,000 | Head of IS | Supplier access register and approved entitlements for the Arkwell accounts | Funded, due 30 Dec 2026 |
| H4 | Customer-data incident escalation, 24-hour notice route | CV-I06 | 90,000 | General Counsel | Approved playbook and witnessed test record | Funded, due 30 Dec 2026 |

Milestones: prerequisites CV-I03 and CV-I04 start immediately after the 20 November 2026 board meeting; dependent controls CV-I01, CV-I02, CV-I05 and CV-I08 follow; evidence packs for H1–H4 are assembled by the Head of IS and sent to Halden by 30 December 2026.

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

Rule (P1-D12): a significant deferral is accepted by an executive within that role's authority, with documented exposure and a follow-up review date. A technical team cannot accept material retained exposure (P1-D08). None of the deferred items is a Halden obligation.

| Deferred initiative | Accountable decision role | Authority caveat | Retained exposure | Review date |
|---|---|---|---|---|
| CV-I09 Backup recovery validation (€105,000) | CEO | D12 gives the CEO executive coordination but sets no monetary limit; the board is informed at the 20 Nov 2026 meeting and may reverse the decision. | Corvant cannot prove it can restore critical systems in time after an outage or ransomware event. | 30 Jun 2027 |
| CV-I10 Vulnerability reporting and remediation (€110,000) | CEO | As above; IT Director (implementer, D12) reports interim patch status but does not accept the risk. | Unpatched weaknesses may stay unseen because monthly reporting does not cover the full system population. | 30 Jun 2027 |
| CV-I11 Awareness behaviour programme (€65,000) | CEO | As above; Head of IS (proposes and monitors, D12) tracks phishing reports but does not accept the risk. | Staff may keep missing or not reporting phishing, and incident trends will not be measured by population. | 30 Jun 2027 |
| CV-I12 External assurance review (€75,000) | CEO, reported to the board | The board retains oversight of security strategy (D12), so this deferral is presented to the board for explicit confirmation. | The board and Halden must rely on internal evidence only, without an independent opinion on control effectiveness. | After the first two CV-I07 quarterly reports |

## 6. Change from `bet.md`

| ID | Bet (€950k) | Cut (€760k) | Why | Consequence |
|---|---|---|---|---|
| CV-I10 | Selected | Deferred | Ceiling −€190k; not contractual; smallest link to verified H1–H3 gaps | Exposure in section 5; patch reporting stays incomplete |
| CV-I12 | Selected | Deferred | Cannot fit with CV-I07 under the ceiling; programme item | No independent assurance in year one |
| CV-I09, CV-I11 | Deferred | Deferred | Unchanged | Unchanged |
| Binding chain CV-I01–I06 (H1–H4) | Selected | Selected | Binding; not reduced by the cut | — |

Total moved from €905,000 to €720,000 (−€185,000). No binding action was removed or relabelled as optional.

## 7. Escalation triggers

These are conditions for escalation, not unmet obligations. All four Halden actions are funded and mapped in section 3.

1. **H1–H4 delivery date.** If any evidence pack is at risk of missing 30 December 2026, the accountable owner escalates within two working days to the CEO and General Counsel (contract interpretation, P1-D12), who inform Halden in writing before the deadline. The obligation stays binding; it is not relabelled as optional (P1-D02).
2. **Warehouse sign-in (H1).** If the CV-I08 alternative sign-in procedure is not in use by all warehouse supervisors by 15 December 2026, the COO escalates to the CEO and H1 is reported as not yet met.
3. **COO authority.** The COO owns CV-I08 in the register but is not named in P1-D12; the CEO confirms the COO's delegated authority at the 20 November 2026 board meeting.
4. **Unallocated €40,000.** The CFO (certifies affordability, P1-D12) decides whether it is held as contingency for H1–H4 delivery or returned.
