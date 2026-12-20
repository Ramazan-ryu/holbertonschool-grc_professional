# Harborline M3P1 Submission Map

This submission separates initial hypotheses from evidence-based assessment. The supplied scenario documents are fictional training materials. The EVR CSVs are evidence exports; they show records but do not, by themselves, prove every operational control is effective.

| File | Evidence source | Purpose | Limitations |
|---|---|---|---|
| `README.md` | Submission map prepared from the supplied task and evidence pack | Lists the submission artifacts, their sources, purposes and limits | Does not add evidence or establish compliance |
| `instinct.md` | Six hypotheses recorded before review; later evidence notes reference `EVR-P1-0001.csv`–`EVR-P1-0004.csv` and D01–D09 | Preserves an initial falsifiable position and records how evidence changed it | Initial hypotheses are not legal conclusions; NIS2 applicability follows the in-scenario brief |
| `1a-flag.txt` | Token supplied by the passed RMM completeness lab check | Records the passed remote-management account completeness checkpoint | A checkpoint token is not proof that every RMM control is effective |
| `obligations.csv` | D01 Northstar contract; D02 Cedarfield contract; D06 regulatory brief; D07 DPA; EVR records | Registers contractual, NIS2 and GDPR duties, roles, triggers, clocks, owners and evidence | Contract duties are supported by the scenario documents; operational status remains unverified where noted |
| `scope.md` | D01, D02, D07, D08; EVR-P1-0001.csv and EVR-P1-0004.csv | Defines the managed-service boundary, client interfaces, dependencies and contested exclusions | Client asset inventory and complete service dependency evidence are not supplied |
| `crosswalk.csv` | NIS2, GDPR, client clauses, NIST CSF 2.0 and ISO/IEC 27001:2022 references | Maps related obligations and outcomes with relationship types and reasons | A mapping does not establish equivalence, legal applicability or control effectiveness |
| `gaps.csv` | EVR-P1-0001.csv–EVR-P1-0004.csv; D01–D09; portal receipts EVR-P1-0006 and EVR-P1-0007 | Records CSF current and target states, affected scope, evidence, actions, owners and priorities | Current observations are bounded by supplied records; patch aging, restore evidence and some operating records remain unresolved |
| `6a-flag.txt` | Token supplied by the passed Compliance gap discovery lab check | Records the passed discovery checkpoint | A checkpoint token is not evidence that every identified gap is remediated |
| `roadmap.md` | Northstar Annex S §8.2; obligations and gaps in this submission | Sequences scope, risk, treatment/SoA, operation, audit, management review and certification gates | Timeline is a plan; it does not prove readiness or certification |
| `transfer.md` | DORA and ISO/IEC 27001:2022 references | Applies the mapping method to a separate fictional financial entity | Applicability assumptions require confirmation for a real entity; no new-sector evidence is claimed |
| `audit.txt` | EVR-P1-0001.csv–EVR-P1-0004.csv, EVR-P1-0006, EVR-P1-0007 and D01–D09 | Summarizes the evidence trail, interview responses and unresolved questions | Does not replace an independent audit or missing operating samples |

## Evidence index

- `EVR-P1-0001.csv`: RMM account population, including local and federated identities.
- `EVR-P1-0002.csv`: Federated identity-provider inventory; it does not include local RMM accounts.
- `EVR-P1-0003.csv`: Backup-job and patch-compliance records.
- `EVR-P1-0004.csv`: Service-desk client-environment inventory.
- `EVR-P1-0006`: Portal identity-provider export, 57 users.
- `EVR-P1-0007`: Portal service-desk environment export, 3 environments.
- `D01`–`D09`: Scenario contracts, questionnaires, regulatory brief, DPA, architecture interview and CSF worksheet.
- `stakeholder_obligations_seed.csv`: Unverified starting obligation-source and responsibility entries.

## Key limitations

The supplied data identifies five enabled local RMM administrators without enforced MFA, two failed backup jobs, and four records with no last restore-test date. Patch percentages are supplied without aging, severity, denominator or contractual threshold. The passed lab tokens record checkpoint results; they do not establish remediation of these operating gaps.
