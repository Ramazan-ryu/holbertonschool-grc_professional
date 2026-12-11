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

## 3. Halden traceability (P1-D02, Annex A — due 30 December 2026)

| ID | Funded work | Evidence due by 30 Dec 2026 |
|---|---|---|
| H1 | CV-I03 → CV-I01 (and CV-I08 for shared warehouse sign-in) | IdP population export and completed registration record incl. all OUs |
| H2 | CV-I04 → CV-I02 | Effective privilege export and named owner approvals / recertification |
| H3 | CV-I04 → CV-I05 | Supplier access register and approved entitlements (Arkwell accounts) |
| H4 | CV-I06 | Approved playbook and witnessed test record |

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

P1-D12: significant deferrals must be accepted by an executive within that role's authority, with documented exposure and a follow-up review date. P1-D08: a technical team cannot unilaterally accept material retained exposure. D12 sets no monetary limits, so each acceptance below is **proposed for the named executive's confirmation and reported to the board on 20 November 2026**.

| ID | Accepting executive (authority) | Retained exposure | Review |
|---|---|---|---|
| CV-I09 Backup recovery validation | CEO (coordinates executive commitments, D12); IT Director informs | Corvant cannot prove it can restore critical systems in time after an outage or ransomware event. | Q2 2027 budget review |
| CV-I10 Vulnerability reporting and remediation | CEO; IT Director informs | Unpatched weaknesses may stay unseen because monthly reporting does not cover the full system population. | Q2 2027 budget review |
| CV-I11 Awareness behaviour programme | CEO; Head of IS informs | Staff may keep missing or not reporting phishing, and reported-incident trends will not be measured by population. | Q2 2027 budget review |
| CV-I12 External assurance review | CEO, with board informed (board retains oversight, D12) | The board and Halden must rely on internal evidence only, without an independent opinion on control effectiveness. | After first two CV-I07 quarterly reports |

## 6. Change from `bet.md`

| ID | Bet (€950k) | Cut (€760k) | Why | Consequence |
|---|---|---|---|---|
| CV-I10 | Selected | Deferred | Ceiling −€190k; not contractual; smallest link to verified H1–H3 gaps | Exposure in section 5; patch reporting stays incomplete |
| CV-I12 | Selected | Deferred | Cannot fit with CV-I07 under the ceiling; programme item | No independent assurance in year one |
| CV-I09, CV-I11 | Deferred | Deferred | Unchanged | Unchanged |
| Binding chain CV-I01–I06 (H1–H4) | Selected | Selected | Binding; not reduced by the cut | — |

Total moved from €905,000 to €720,000 (−€185,000). No binding action was removed or relabelled as optional.

## 7. Decision points to escalate (not claimed as complete)

1. **Delivery date, not funding, is the main contractual risk.** Funding H1–H4 does not prove completion by 30 Dec 2026, about six weeks after the board meeting. Escalate to the **CEO and General Counsel** (contract interpretation, D12) to confirm with Halden what dated evidence will be accepted on that date, and to agree any phasing in writing before the deadline (P1-D02 allows phasing of enhancements, not relabelling).
2. **Warehouse sign-in alternative (H1).** P1-D09 requires an alternative sign-in procedure for shared scanners. If CV-I08 cannot deliver it by 30 Dec, escalate to the **COO and CEO**; do not record H1 as met.
3. **COO authority.** The COO owns CV-I08 in the register but is not named in P1-D12. Confirm the COO's delegated authority with the CEO.
4. **Unallocated €40,000.** CFO to decide whether it is held as contingency for H1–H4 delivery or returned.

No residual risk is accepted by this document until the named executives confirm.
