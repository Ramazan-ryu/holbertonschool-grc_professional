# Information security objectives

**Owner:** Head of Information Security
**Recorded approver:** Head of Information Security (RFC-P2-0017); CEO endorsement of the targets is still open
**Controlled record:** DMS-055 (published, version 2.6 in EVR-P2-0005)
**First measurement period:** Q1 2027 (1 January to 31 March 2027)
**Scope:** in-scope managed services, as defined in the P1 approved `scope.md`

## How to read the baselines

- **Measured** baselines were calculated from EVR-P2-0001, the 140-row all-status register export.
- **Not measured** means the project evidence contains no operating data. Q1 2027 sets the baseline. The target is provisional until management review confirms it.
- Targets describe the desired state. They are not evidence that a control works today.

## A. Compliance activity

These show whether ISMS work is being done. They do not show that risk has fallen.

| Field | A1: Core documents under control | A2: Register integrity |
|---|---|---|
| Outcome | Staff and auditors can rely on the 11 core documents | The register has no defects that break trust or links |
| Baseline | **Measured: 0 of 11 (0%).** None has an approver or review date; DMS-055 and DMS-111 also lack an owner | **Measured: 7 known defects.** 4 blank owners, 1 shared-title group (3 records, also a 2013/2022 clash), 2 obsolete records. Dangling references: not measured |
| Latest result (EVR-P2-0005) | 11 of 11 (100%) | 0 of the 7 known defects remain; the DMS clean-state check passed |
| Target | 100% by 31 March 2027, then maintained | 0 by 31 January 2027, then maintained |
| Formula | core documents that are published with an owner, approver, version and future review date / 11 x 100 | blank owners + shared-title groups + obsolete records + dangling references |
| Period | Monthly | Monthly |
| Owner | Head of Information Security | Head of Information Security |
| Data source | All-status DMS register export; `docmap.csv` | All-status DMS register export; DMS integrity check |
| Review cadence | Monthly check, quarterly management report | Monthly check, quarterly management report |
| Response to deviation | Owner corrects within 10 working days; an overdue approval goes to the CEO | Repair links before archiving; log a corrective action if a defect repeats |

## B. Control effectiveness

These show whether controls achieve the intended result.

| Field | B1: Leaver access removed | B2: Services can be restored |
|---|---|---|
| Outcome | Former staff cannot reach Harborline or customer systems | Backups restore usable services within the agreed time |
| Baseline | Not measured; set in Q1 2027 | Not measured; set in Q1 2027 |
| Target | 100% within 24 hours of the leaving time | At least 95% of tests, and every critical service tested yearly |
| Formula | leavers with all access disabled within 24 hours / all leavers x 100 | restores verified as usable within the recovery time / restores attempted x 100 |
| Period | Monthly | Quarterly |
| Owner | IT Operations, with HR supplying leaver data | IT Operations |
| Data source | HR leaver list matched to identity and RMM account logs | Restore test records and timestamps |
| Review cadence | Monthly service review | Quarterly service review |
| Response to deviation | Disable access immediately, check for use after leaving, record the cause | Repeat the test within 10 working days; raise a risk if a critical service fails |

| Field | B3: Incidents contained quickly | B4: Risk treatments work |
|---|---|---|
| Outcome | High-severity incidents cause less customer harm | Completed treatments reduce risk to the planned level |
| Baseline | Not measured; set in Q1 2027 | Not measured; set in Q1 2027 |
| Target | At least 90% contained within 4 hours | At least 90% confirmed effective at the 90-day check |
| Formula | high-severity incidents contained within 4 hours of detection / all high-severity incidents x 100 | treatments whose tested residual risk meets the planned level / treatments due a 90-day check x 100 |
| Period | Quarterly | Quarterly |
| Owner | Service Delivery Head | Head of Information Security, using risk owner decisions |
| Data source | Incident tickets with detection and containment times | Risk register, treatment plan and control test records |
| Review cadence | After each incident, and quarterly | Quarterly risk review |
| Response to deviation | Review the incident within 5 working days and correct the cause | Reopen the risk, then choose new treatment or have the risk owner accept it |

| Field | B5: Staff use the current instruction |
|---|---|
| Outcome | Helpdesk and RMM staff follow the approved process, not an old copy |
| Baseline | Not measured; set in Q1 2027 |
| Target | At least 95% |
| Formula | sampled tickets handled using the current approved procedure / tickets sampled x 100 |
| Period | Quarterly, at least 20 tickets, or all tickets if there are fewer |
| Owner | Service Delivery Head |
| Data source | Ticket sample compared with the DMS version in force on the ticket date |
| Review cadence | Quarterly |
| Response to deviation | Correct affected work, remove the old copy, brief the team and sample again next month |

## Rules for reporting

- If the denominator is zero, report "no events", not 100%.
- Report the count with every percentage.
- If data is missing, report "not measured" and log the gap.
- Two missed periods in a row trigger a corrective action under clause 10.2.
- The quarterly result goes to management review. Changes to a target need CEO approval and stay in the version history.

## Sources

EVR-P2-0001 (baseline) and EVR-P2-0005 (latest register state); D01 and D02 (needs and roles); ISO/IEC 27001:2022 clauses 6.2, 9.1, 9.3 and 10.2. Time limits and percentages are proposed management targets, not figures taken from the standard.
