# Compliance gap assessment: Harborline Managed Services (M3 P1)

ISO/IEC 27001 gap assessment prepared in the role of ISMS Manager. All people, clients and records are fictional training data.

## 1. Submission map

Every submitted file is listed with its own evidence source, purpose and limitation. IDs such as EVR-P1-0001 are explained in section 2, and D01 to D09 in section 3.

| File (task) | Purpose | Evidence source | Limitation |
|---|---|---|---|
| `README.md` (all) | Lets a reviewer find each file and trace it to its evidence | Row counts recalculated from the CSV files of EVR-P1-0001 to EVR-P1-0004; document names from the artifact pack | It summarises the other files and proves nothing on its own. It does not restate export run times or population hashes, which are on the portal receipts |
| `instinct.md` (0) | Records six starting hypotheses (H1 to H6), each with an owner, likely conflict and verification question | The project brief; written before the pack documents were opened | Hypotheses only. It cites no export and must not be used to support a finding |
| `1a-flag.txt` (1) | Holds the token for the RMM evidence checkpoint | Issued by the lab page "Check my lab" for a full RMM population, matching the 62 accounts in EVR-P1-0001 | Confirms that the evidence request was complete. It does not show that the RMM controls are adequate |
| `obligations.csv` (2) | Registers 38 rows (OBL-01 to OBL-38) with role, trigger, deadline, owner, clause and linked gap | Contract terms: D01 and D02. Processor terms: D07 and GDPR Arts 28, 30, 32 and 33. Roles: D06. Statutory duties: NIS2 Arts 3, 20, 21 and 23, and Regulation 2024/2690. Affected population: EVR-P1-0001 to EVR-P1-0004 | NIS2 and processor roles are taken from D06 and not confirmed by counsel. For notification rows, EVR-P1-0004 shows only which environments are served, not that a notice process works |
| `scope.md` (3) | Defines the certification boundary and defends four contested exclusions | RMM reach: EVR-P1-0001, EVR-P1-0002 and D08. Services: EVR-P1-0004. Clause limits: D01 Annex S §8.2 and D02. Processor role: D06 and D07 | D08 says operators are shared between clients, but EVR-P1-0001 lists each account under one environment. Shared reach is therefore an assumption |
| `crosswalk.csv` (5) | Types 28 mappings and explains why similar duties are not equivalent | Contract clauses in D01 and D02; legacy numbering need from D05; texts of NIS2, GDPR, Regulation 2024/2690 and NIST CSF 2.0; ISO/IEC 27001 control references | The mapping type is the assessor's judgement. ISO wording is not in the pack and must be checked against a licensed copy |
| `6a-flag.txt` (6) | Holds the token for the discovery checkpoint | Issued by "Check my lab" for `obligations.csv` and `gaps.csv` with traceable clauses and export IDs | Confirms that references are grounded. It does not confirm legal interpretation or close any gap |
| `gaps.csv` (7) | Records 13 gaps (GAP-01 to GAP-13) with current state, target state, client scope, action, owner and priority | MFA: EVR-P1-0001 compared with EVR-P1-0002. Backup, test and patch: EVR-P1-0003. Client scope: EVR-P1-0004. Structure: D09 | A target is a plan, not an existing control. The 95% patch target and 90-day restore-test interval are proposals. Patch age and backup encryption are not in the export |
| `roadmap.md` (8) | Sequences certification over twelve months with owners, dependencies, gates and proof of readiness | Dates and milestones: D01 Annex S §8.2 and D02. Urgent work: GAP-01 to GAP-09 in `gaps.csv`. Boundary: `scope.md` | The contracts do not say when their 12 months start. Owners and durations are proposals, and no audit has taken place |
| `transfer.md` (9) | Applies the method to five DORA requirements for a different, fictional financial provider | DORA Arts 5, 19, 24, 28 and 30, and ISO/IEC 27001:2022 clause and control references | Desk-based. The entity type is assumed and no system evidence was collected, so it makes no compliance finding |
| `audit.txt` (10) | Traces five findings (E1 to E5) to their source and lists nine open questions (Q1 to Q9) | EVR-P1-0001 to EVR-P1-0004 with file hashes; D01, D02, D06, D07 and D08; rows in `obligations.csv`, `gaps.csv` and `crosswalk.csv` | Portal receipts are not reproduced (Q1). It cannot settle account misuse, access reviews or NIS2 Art 20 approval |

OBL, GAP, H, E and Q numbers are labels created in this submission. They are not lab evidence IDs.

## 2. Lab evidence

These are the only four lab export IDs used.

| Export | Population | Supports | Does not show |
|---|---|---|---|
| EVR-P1-0001, RMM inventory | 62 accounts: 57 federated and 5 local, in 3 environments | 5 enabled local administrators have no enforced MFA: RMM-009, RMM-017, RMM-033, RMM-051 and RMM-059 | Access reviews, permission reach or account misuse |
| EVR-P1-0002, identity provider | 57 federated identities | MFA is enforced for all 57 | The 5 local administrators, whose owners are absent |
| EVR-P1-0003, backup and patch | 36 systems, 12 in each environment | Failed jobs: CED-01 and HAR-02. No test: CED-06, NOR-09, HAR-03 and HAR-12. 14 systems are below 90% patched | Patch age, encryption or the meaning of `lastTest` |
| EVR-P1-0004, service scope | 3 environments: Northstar Healthcare, Cedarfield Logistics and Harborline Internal | All three are under managed remote tooling | Whether any control or notice process operates |

## 3. Artifact pack documents

These are obligations or claims to test, not proof that a control works.

| ID | File in the pack |
|---|---|
| D01 | `D01_client_contract_northstar.md` |
| D02 | `D02_client_contract_cedar.md` |
| D03 | `D03_questionnaire_northstar.md` |
| D04 | `D04_questionnaire_cedarfield.md` |
| D05 | `D05_questionnaire_harborline_internal_assessor.md` |
| D06 | `D06_regulatory_brief.md` |
| D07 | `D07_data_processing_agreement.md` |
| D08 | `D08_architecture_interview.md` |
| D09 | `D09_csf_current_target_template.md` |

`stakeholder_obligations_seed.csv` is an unverified note and was not used as evidence.

## 4. Trace example

GAP-01 in `gaps.csv` cites EVR-P1-0001 and EVR-P1-0002. Matching the exports on `ownerId` leaves five unmatched owners: EMP-009, EMP-017, EMP-033, EMP-051 and EMP-059. All five are local administrators with `mfaEnforced=false`. OBL-17 in `obligations.csv` gives the related NIS2 duty, `roadmap.md` schedules the correction for M1, and finding E1 in `audit.txt` records the limit: this shows weak access control, not misuse.
