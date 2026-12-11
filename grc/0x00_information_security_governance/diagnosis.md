# Diagnosis — Corvant Logistics security posture (P1)

Scope: which statements in the draft strategy (P1-D03, v0.7, unapproved) can be relied on. Sources: portal exports (EVR-P1-…), artifact-pack records (P1-D01…D12), CFO thread and `data/initiatives.csv`. Observations are stated first; interpretation is marked as such.

## Evidence table

| Draft claim (P1-D03) | Source / evidence ID | Verified observation | Population / scope | Why it matters |
|---|---|---|---|---|
| "MFA is present everywhere that matters" (and the 94% headline, P1-D07) | EVR-P1-0019, SHA-256 `f03a7df497f272f60ab6e0d29d78aaef35a9648a4c312d8e6915cbd12f34d08d`; P1-D07 | 51 of 60 accounts registered (85%). Office/Other 47/50 (94%); Warehouse supervisors 4/10 (40%). | Identity-provider export, Office and Warehouse OUs, extracted 2026-11-04 09:00 UTC. P1-D07 states the 94% excluded warehouse OUs. | The 94% figure is true only for office OUs. Halden H1 explicitly includes warehouse supervisors. |
| "Administrator rights are limited to the core IT team" | Direct: EVR-P1-0020, SHA-256 `030e65dc2f23fe421153fc62fe45e5fd1409415c8aaad59818d9f311c858c315`. Effective: EVR-P1-0021, SHA-256 `73290c843ad97c3e1b469fda26b8ecccb5a2a53be6af4d4eb3fb63ecec4fb397` | Direct: 10 rows — 9 named Corvant users and the group `Arkwell-Operators`. Effective (nested expanded): 11 user accounts, including one Arkwell partner account and one Arkwell shared account. | Domain Admins, at extraction; account type, company, enabled state and membership path included. | The claim is false for effective privilege. External and shared identities hold domain-admin rights (Halden H2, H3). |
| "Access review activity is embedded in ordinary service operations" | EVR-P1-0022, SHA-256 `42b0e0f366aca6fe139e1cc4df41733a37f781482e973b5cb1df1590b6cbca91`; P1-D05; P1-D04 (COR-R03) | 72 tickets returned; none of type "Access review". Other types: endpoint issue, network change, password reset. | Ticket types incl. Access review; opened 2025-01-01 to 2026-12-31 (24-month window). | No recorded review in that system and window. Internal audit (P1-D05) also received no dated recertification file. |
| "Halden will accept a strong board narrative" | P1-D01, P1-D02 | Halden: "Progress statements alone are not completion evidence." Annex A names acceptance evidence for each action. | Contract schedule and Annex A. | Narrative cannot satisfy H1–H4; dated evidence is required by 30 Dec 2026. |

## Warehouse-supervisor MFA

Observed: EVR-P1-0019 contains all 10 warehouse-supervisor accounts; 4 were registered and 6 were not at extraction. Full population: 51/60 (85%). The 94% headline (P1-D07) covers office and corporate OUs only and explicitly excludes warehouse OUs.

Reading: the headline overstates company coverage by applying an office-only rate to all staff. This export shows registration, not enforcement; it does not show whether a compensating control exists. P1-D09 explains the operational cause (shared scanners, shift handovers) but states this cannot justify untraceable elevated identities.

## Privileged access

Observed: the direct view (EVR-P1-0020) shows 9 named users plus the `Arkwell-Operators` group. The effective view (EVR-P1-0021) shows 11 user accounts: the 9 Corvant users and two Arkwell accounts inherited through `Arkwell-Operators` — one partner account and one shared account.

Reading: a direct-only review would miss both external identities. The shared account cannot be attributed to one person (compare incident COR-INC-073, "no attributable individual established", P1-D06). The export does not show business justification, current custody of the shared credential, or actual use.

## Access-review evidence position (24 months)

Observed: no "Access review" ticket in EVR-P1-0022 for 2025-01-01 to 2026-12-31. P1-D05: audit has not received a dated recertification file or ticket reference.

Defensible conclusion: "No access-review record was found in the service desk for the requested types and window." This is **not** proof that no review ever happened; reviews could exist outside the service desk or under another ticket type. It does mean Corvant cannot currently evidence the quarterly reviews its draft policy references.

## Halden obligations — binding versus optional

Binding (P1-D02, Annex A, all due **30 December 2026**):

| ID | Binding action (summary) | Acceptance evidence required | Current evidence position |
|---|---|---|---|
| H1 | MFA for all human access to relevant business applications, explicitly incl. warehouse supervisors | IdP population export + completed registration incl. all OUs | Not met: 51/60; warehouse 4/10 (EVR-P1-0019) |
| H2 | Identify and review all effective privileged accounts incl. nested and service/shared; named approvals | Effective privilege export + owner approvals / recertification | Export exists (EVR-P1-0021); no review or approval record (EVR-P1-0022, P1-D05) |
| H3 | Supplier privileged access under named sponsorship, scope and expiry | Supplier access register + approved entitlements | Not evidenced: Arkwell accounts hold domain-admin rights via nested group; no register in pack |
| H4 | Customer-data incident escalation and 24-hour notification route | Approved playbook + witnessed test record | Not evidenced: "procedure draft only" (P1-D04, COR-R05) |

Optional improvements (not contractual): the initiatives tagged `Programme` in `data/initiatives.csv` (CV-I07 to CV-I12) and the dashboard focus suggested in P1-D03 (CV-I07, CV-I10, CV-I12). P1-D02 allows phasing of enhancements but "must not silently relabel a binding action as optional".

## Three most consequential discrepancies

1. **MFA coverage is overstated.** The 94% headline excludes warehouse OUs; full population is 85%, warehouse supervisors 40% — directly against H1.
2. **Domain-admin rights extend to a supplier and a shared account** through a nested group, contrary to "limited to the core IT team" — against H2 and H3.
3. **There is no evidence of access reviews** in the 24-month service-desk window, while the draft says reviews are embedded in operations — against H2.

## Information that could change this assessment

- A dated access-recertification record held outside the service desk (would change point 3).
- Evidence of MFA enforcement or an approved compensating sign-in procedure for warehouse supervisors (would qualify point 1, not satisfy H1).
- A supplier access register with named Arkwell sponsor, scope and expiry (would partly address H3).
- General Counsel's interpretation of "relevant business applications" in H1 (could change the H1 population).
