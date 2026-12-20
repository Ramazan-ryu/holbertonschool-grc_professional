# Harborline M3P1 Submission Map

This map distinguishes submitted work products from the evidence used to prepare them. The scenario documents and datasets are training materials.

## Submission files

| File | Evidence source | Purpose | Limitation |
|---|---|---|---|
| `README.md` | Submission contents and supplied evidence inventory | Maps each work product and evidence source | Index only; it adds no control evidence |
| `instinct.md` | Initial hypotheses recorded before evidence review; post-review references D01–D09 and EVR-P1-0001.csv–EVR-P1-0004.csv | Preserves six falsifiable starting hypotheses and notes evidence that changed the assessment | Hypotheses are not legal findings |
| `1a-flag.txt` | Token shown by the passed RMM completeness check | Records that checkpoint token | Does not prove each RMM control is effective |
| `obligations.csv` | D01, D02, D06, D07; EVR-P1-0001.csv–EVR-P1-0004.csv | Registers contractual, NIS2 and GDPR obligations, roles, triggers, deadlines and evidence | Legal applicability and operational status are identified separately |
| `scope.md` | D01, D02, D07, D08; EVR-P1-0001.csv and EVR-P1-0004.csv | Defines managed-service scope, interfaces, dependencies and contested exclusions | Supplied records do not provide a complete client asset inventory |
| `crosswalk.csv` | D01, D02, D06, D07; cited NIS2, GDPR, NIST CSF 2.0 and ISO/IEC 27001:2022 references | Maps related requirements and distinguishes non-equivalent duties | A mapping does not establish equivalence or compliance |
| `gaps.csv` | EVR-P1-0001.csv–EVR-P1-0004.csv; EVR-P1-0006; EVR-P1-0007; D01–D09 | Records CSF observations, targets, evidence, actions, owners and priorities | Each current-state observation is tied to source IDs; records do not by themselves prove remediation |
| `6a-flag.txt` | Token shown by the passed Compliance gap discovery check | Records that checkpoint token | Does not prove that identified gaps have been remediated |
| `roadmap.md` | Northstar Annex S §8.2; obligations and gaps in this submission | Sequences scope, risk, treatment, operation, audit, management review and certification gates | A planned sequence is not proof of readiness or certification |
| `transfer.md` | DORA and ISO/IEC 27001:2022 references | Applies the mapping method to a separate fictional financial entity | Assumptions require confirmation for a real entity; no new-sector exports are claimed |
| `audit.txt` | EVR-P1-0001.csv–EVR-P1-0004.csv; EVR-P1-0006; EVR-P1-0007; D01–D09 | Summarizes the evidence trail, interview responses and unresolved questions | Does not replace an independent audit or additional operating samples |

## Evidence inventory

| Supplied evidence file | Source and contents | Used for | Limitation |
|---|---|---|---|
| `EVR-P1-0001.csv` | RMM accounts RMM-001–RMM-062; fields include client, identity kind, role, MFA and owner | RMM population, local/federated comparison and MFA observations | CSV content alone does not establish every operating control |
| `EVR-P1-0002.csv` | IDP inventory for federated owner IDs | Reconciliation against RMM accounts | Federated identities only; not the RMM account population |
| `EVR-P1-0003.csv` | Backup job IDs BKP-001–BKP-036, client, system, status, last test and patch percentage | Client-level backup, restore-test and patch observations | Contains no patch aging, severity or contractual threshold |
| `EVR-P1-0004.csv` | CLI-1 Northstar Healthcare, CLI-2 Cedarfield Logistics, CLI-3 Harborline Internal | Environment scope and service owner | Three listed environments do not independently prove the full contracted asset inventory |
| `EVR-P1-0006` | Portal IDP export; 57 users | Federated identity comparison | IDP export does not include tool-local RMM identities |
| `EVR-P1-0007` | Portal service-desk export; 3 environments | Environment scope cross-check | Environment list does not establish backup/patch coverage per asset |
| `stakeholder_obligations_seed.csv` | Draft rows SRC-01–SRC-06 with sources, draft responsibilities and `Unverified` state | Starting obligation-source inventory | Seed entries are explicitly unverified and are not treated as proof of binding obligations |
| `D01_client_contract_northstar.md` | Northstar Annex S §§4.2, 6.1 and 8.2 | Audit rights, incident notice and certification/scope requirements | Scenario training contract; implementation evidence must be assessed separately |
| `D02_client_contract_cedar.md` | Cedarfield Schedule S §§3, 7 and 9 | Role-based review, audit sampling and incident escalation | Scenario training contract; implementation evidence must be assessed separately |
| `D03_questionnaire_northstar.md` | Northstar supplier questionnaire | Identifies customer evidence requests | Questionnaire questions are not proof that controls operate |
| `D04_questionnaire_cedarfield.md` | Cedarfield supplier questionnaire | Identifies customer evidence requests | Questionnaire questions are not proof that controls operate |
| `D05_questionnaire_harborline_internal_assessor.md` | Internal assessor questionnaire and legacy ISO crosswalk reference | Identifies internal assessment prompts | Questionnaire is not evidence of implementation |
| `D06_regulatory_brief.md` | In-scenario NIS2 scope and role assumptions | NIS2 Articles 20, 21 and 23 analysis | Fictional exercise assumption, not a real-world legal determination |
| `D07_data_processing_agreement.md` | Northstar controller/Harborline processor terms | GDPR processor-role and assistance analysis | Applies to the described Northstar processing; do not assume identical Cedarfield terms |
| `D08_architecture_interview.md` | RMM gateway, local accounts, shared operators and client-interface statements | Scope and RMM dependency analysis | Interview statement should be corroborated with technical records |
| `D09_csf_current_target_template.md` | CSF worksheet prompts | Current/target profile structure | Prompts are not observed control evidence |
| `README.txt` | Archive note stating the pack contains fictional documents/static data and directs learners to the Service Desk Portal for live evidence | Evidence provenance and limitations | Not a project submission map and not a live-state export |

## Itemized observations referenced in `gaps.csv`

- Local RMM MFA: EVR-P1-0001.csv records RMM-009, RMM-017, RMM-033, RMM-051 and RMM-059 as local administrators with `mfaEnforced=false`. Their owner IDs EMP-009, EMP-017, EMP-033, EMP-051 and EMP-059 do not appear in EVR-P1-0002.csv.
- Failed backup jobs: EVR-P1-0003.csv records BKP-013 for Cedarfield Logistics and BKP-026 for Harborline Internal with `jobStatus=failed`.
- Missing last-test values: EVR-P1-0003.csv records `lastTest=none` for CED-06, HAR-03, HAR-12 and NOR-09.
- Patch values below 90%: EVR-P1-0003.csv records CED-03–CED-07, HAR-06–HAR-10 and NOR-01–NOR-04 below 90%. The CSV does not state that 90% is a contractual or policy threshold.

## Checkpoint tokens

The contents of `1a-flag.txt` and `6a-flag.txt` are tokens issued by the lab checks. They record checkpoint results and are not evidence that the underlying control gaps have been remediated.
