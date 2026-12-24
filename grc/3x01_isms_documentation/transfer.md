# Transfer: a lean document set for a 40-person firm

## Decision

**Control ten documents. Do not buy or adopt a full policy toolkit.** Ten is a management choice for this firm. ISO/IEC 27001 does not set a number of documents.

## The firm and scope

"Brightwater Translations" is an invented 40-person firm that translates confidential contracts and technical documents. It has one office, hybrid staff and about 60 freelance translators.

**Proposed scope:** receipt, translation, review, delivery and deletion of client documents, including the staff, cloud services and freelancers involved. The public marketing website is outside the scope because it is assumed to hold no client documents.

No system, register or export from this firm has been examined. Everything below rests on the stated assumptions.

## Assumptions and uncertainties

| Assumption | Uncertainty | Effect if wrong |
|---|---|---|
| Work runs on standard cloud services | Self-hosted systems may exist | Add backup and system operation procedures |
| The firm writes no software | Staff may maintain scripts or client integrations | Add secure development rules |
| Freelancers access client files | The access method is unknown | Change the supplier and access rules |
| Contracts contain ordinary confidentiality terms | Some clients may set specific controls | Add client-specific requirements |
| Personal data appears in some documents | Volume and sensitivity are unknown | Privacy law may require more records |
| One manager can run the ISMS part time | Workload and competence are untested | Assign more people or outside help |

## The ten controlled documents

"Required" means ISO/IEC 27001:2022 calls for the documented information. It does not require these titles or separate files.

| # | Document | Clause or control principle | Status | Why this firm needs it |
|---|---|---|---|---|
| 1 | Scope and context | 4.1-4.3 | Scope required; context optional | Settles whether freelancers and cloud services are covered |
| 2 | Information security policy | 5.2 | Required | Gives direction and authority |
| 3 | Risk assessment and treatment method | 6.1.2, 6.1.3 | Required | Makes risk decisions repeatable |
| 4 | Risk register and treatment plan | 6.1.3, 8.2, 8.3 | Required | Records risks, owners, decisions and results |
| 5 | Statement of Applicability | 6.1.3 d) | Required | Explains which controls are included or excluded, and why |
| 6 | Objectives, competence and performance record | 6.2, 7.2, 9.1 | Required | Joins targets, training evidence and results |
| 7 | Audit, management review and corrective action file | 9.2, 9.3, 10.2 | Required | Keeps the improvement cycle in one place |
| 8 | Document and change control rule | 7.5, 6.3 | Optional as a separate document | Document control and planned change are required; this one-page rule is the chosen method |
| 9 | Staff security handbook | Principles: acceptable use, access, remote working, incident reporting | Optional format | One readable guide replaces many short policies |
| 10 | Client file and freelancer security procedure | 8.1; principles: supplier security, information transfer, deletion | Depends on risk and the SoA | Covers the firm's most likely exposure |

Contracts, training certificates, access logs and restore results are **records**. They must be kept where needed as evidence, but they are not extra policies.

## Left out for now

- **One policy for each Annex A control.** Annex A is used to check that no necessary control has been missed. It is not a list of documents to write.
- **An ISMS manual.** It would mostly repeat the standard.
- **A secure development policy.** The firm is assumed not to develop software.
- **Separate clean desk, password and remote working policies.** The handbook can cover them.

## Evidence that would overturn the decision

| New evidence | Change |
|---|---|
| A client contract or law requires a named document | Add it, citing that source rather than ISO 27001 |
| The risk assessment finds custom software or self-hosted systems | Add a focused procedure |
| Sensitive health, legal or government material is common | Reassess classification, supplier and incident rules; split document 10 if needed |
| Staff cannot find or follow a rule in the handbook | Give that rule its own short procedure |
| An audit finds a clause without adequate evidence | Create or change the smallest record that closes the gap |
| A document supports no decision or process for 12 months | Merge or retire it, unless it is required |

## First check before approval

Interview the operations lead, trace three client files from receipt to deletion, and review client contracts, cloud services and freelancer access. If those checks contradict an assumption, revise the scope and risk assessment before approving the ten documents.
