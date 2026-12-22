# Compliance gap assessment: Harborline Managed Services (P1)

ISO/IEC 27001 gap assessment for a fictional managed service provider, prepared in the role of ISMS Manager. It separates law, signed contract clauses, technical findings and voluntary frameworks, and tests written claims against exported evidence.

All people, clients and records are fictional training data. This is not legal advice.

## Main findings

- **Hidden administrators:** 5 of 62 RMM accounts are local administrators without enforced MFA. The identity-provider report shows 100% enforcement because it does not include them.
- **Client-level gaps:** 2 of 36 backup jobs failed, 4 systems have no recorded test, and 14 systems are below 90% patch compliance.
- **Different clocks:** the Northstar, Cedarfield, NIS2 and GDPR notices have different triggers, recipients and deadlines.
- **Certification dates:** if the 12-month periods start on the contract effective dates, a new 12-month programme finishes after both client milestones.

## Submitted files

| File | Task | Description | Evidence source |
|---|---|---|---|
| `README.md` | All | This guide to the files and evidence | All files below |
| `instinct.md` | 0 | Six starting hypotheses about obligation sources | Project brief only; not evidence |
| `1a-flag.txt` | 1 | Token for the RMM evidence checkpoint | Lab "Check my lab" page |
| `obligations.csv` | 2 | Register of 38 rows with role, trigger, deadline, owner, clause and evidence, including lookalikes that Harborline does not owe | D01, D02, D03, D04, D06, D07; official NIS2, GDPR and 2024/2690 texts; EVR-P1-0001 to 0004 |
| `scope.md` | 3 | Proposed certification boundary, interfaces, processor roles and contested exclusions | D01, D02, D06, D07, D08; EVR-P1-0001 to 0004 |
| `crosswalk.csv` | 5 | 28 typed mappings between contracts, NIS2, GDPR, ISO/IEC 27001 and CSF 2.0 | D01, D02, D05, D07; official legal and NIST texts; ISO/IEC 27001 control references |
| `6a-flag.txt` | 6 | Token for the discovery checkpoint | Lab "Check my lab" page |
| `gaps.csv` | 7 | 13 gaps with current and target CSF state, action, owner and priority | EVR-P1-0001 to 0004; clauses in `obligations.csv`; D09 as template |
| `roadmap.md` | 8 | Twelve-month plan with owners, dependencies and decision gates | `gaps.csv`, `obligations.csv`, `scope.md`; D01 and D02 |
| `transfer.md` | 9 | Five DORA requirements mapped to ISO/IEC 27001 for another organisation | DORA text and ISO/IEC 27001 references; no lab evidence |
| `audit.txt` | 10 | Trace from findings to evidence, with assumptions and open questions | All files above and EVR-P1-0001 to 0004 |

## Lab evidence

| Reference | Content | Population |
|---|---|---|
| EVR-P1-0001 | RMM inventory | 62 accounts: 57 federated and 5 local, in 3 environments |
| EVR-P1-0002 | Identity-provider MFA report | 57 federated identities |
| EVR-P1-0003 | Backup, last test and patch compliance | 36 systems: 12 in each of 3 environments |
| EVR-P1-0004 | Service scope | 3 environments: Northstar Healthcare, Cedarfield Logistics, Harborline Internal |

Row counts were recalculated from the CSV exports. Run time and population hash are on each portal scope receipt. SHA-256 hashes of the CSV files used are in `audit.txt`.

## Artifact pack references

| ID | Document |
|---|---|
| D01 | Northstar Healthcare agreement, Annex S |
| D02 | Cedarfield Logistics MSA, Schedule S |
| D03, D04 | Northstar and Cedarfield questionnaires (ISO/IEC 27001:2022) |
| D05 | Internal assessor questionnaire (legacy ISO/IEC 27001:2013 numbering) |
| D06 | Regulatory brief |
| D07 | Northstar data-processing addendum |
| D08 | Architecture interview |
| D09 | CSF 2.0 current and target profile template |

These documents contain obligations and claims. They do not prove that a control works. The pack's `stakeholder_obligations_seed.csv` is unverified and was not used as evidence.

## How the files connect

1. Each row in `obligations.csv` cites a clause, an export and at least one `gapId`.
2. Each `gapId` leads to a row in `gaps.csv` with the action and owner.
3. `roadmap.md` places the gaps in the certification programme.
4. `audit.txt` lets a reviewer follow the main conclusions back to their source.

## Limits

- Harborline's NIS2 and processor roles come from the training brief and are not confirmed by counsel.
- Owners, the 95% patch target and the 90-day restore-test interval are proposals.
- No Cedarfield data-processing agreement was found in the pack.
- The exports do not prove access reviews, incident notifications or management approval. See the open questions in `audit.txt`.
- P1 is read-only, so no change was made to any system.
