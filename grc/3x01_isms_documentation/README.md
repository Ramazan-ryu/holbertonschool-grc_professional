# P2: Harborline ISMS documentation

This folder defines a small, controlled ISMS document set for Harborline Managed Services, a fictional company. It covers clauses 4-10 of ISO/IEC 27001:2022, including Amendment 1:2024, with **11 core documents** instead of 140 templates.

## Current state

- **DMS state:** EVR-P2-0005, a full export taken after the changes in RFC-P2-0001 to RFC-P2-0023.
- **Clean-state check:** passed. Both flag files hold the tokens issued by Check my lab.
- **Core set:** all 11 documents are published with an owner, approver, version and review date (2027-12-21).
- **Still open:** the recorded approver is the Head of Information Security, who also owns eight of the 11. The portal does not list a CEO, so CEO endorsement of the policy is not claimed.
- **Scope:** the P1 approved `scope.md` is the authority. It was not in the P2 source files, so its wording must be compared with `policy.md` before the CEO endorses it.

## Submitted files

The two flag files are separate: `2a-flag.txt` belongs to Task 2 and `7a-flag.txt` belongs to Task 7.

| File | Task | What it contains | Evidence source | Limitation |
|---|---|---|---|---|
| `README.md` | All | Guide to the files and their evidence | All sources below | Summarises other files; it is not evidence by itself |
| `instinct.md` | 0 | Twenty provisional choices, a verification plan and a later comparison | General ISO knowledge; EVR-P2-0001 for the comparison only | Drafted after the exports were downloaded, as the file states |
| `docmap.csv` | 2 | Clause map for 4-10, with required and optional items separated | EVR-P2-0002, EVR-P2-0003, EVR-P2-0005, RFC receipts, D01-D05 | Document text is not visible in the portal, so content was not verified |
| `2a-flag.txt` | 2 | Token for the document map check | Check my lab, using `docmap.csv` | Shows that the map passed the lab check, not that documents are complete |
| `policy.md` | 4 | Information security policy | P1 `scope.md`, D01, D02, EVR-P2-0002, EVR-P2-0005 (DMS-050) | CEO endorsement is open; P1 scope wording still needs comparison |
| `objectives.md` | 5 | Two compliance and five control-effectiveness measures | EVR-P2-0001, EVR-P2-0005, D01, D02 | No operating data yet; five baselines are marked "not measured" |
| `isms.drawio` | 6 | ISMS process model with COBIT 2019 and APO13 links | D02, D03, `docmap.csv` | Shows the intended design, not proof of operation |
| `control.csv` | 7 | Log of 23 applied DMS requests | RFC-P2-0001 to RFC-P2-0023; EVR-P2-0001 for old values | P2 applies edits at once, with no separate approval workflow |
| `7a-flag.txt` | 7 | Token for the clean DMS state | Check my lab, using the live DMS state | Shows the state when checked; later edits could change it |
| `transfer.md` | 8 | Ten-document decision for an invented 40-person firm | Stated assumptions; no Harborline records | No system or export from that firm was examined |
| `audit.txt` | 9 | Evidence trail, verified facts and open questions | All files above | Lists missing evidence in sections 7 and 8 |

## Evidence register

| Reference | Content | Created (UTC) | Rows | SHA-256 (first 16 characters) |
|---|---|---|---|---|
| EVR-P2-0001 | Register, all statuses, before changes | 2026-12-21 03:27:13 | 140 | `88ce8e29dd626053` |
| EVR-P2-0002 | AI drafts | 2026-12-21 03:27:19 | 3 | `0a02d06fb09b4f9b` |
| EVR-P2-0003 | Legacy toolkit clause claims | 2026-12-21 03:27:24 | 7 | `827404ab0e6c1a24` |
| EVR-P2-0004 | Register, all statuses, after clean-up | 2026-12-21 03:42:50 | 140 | `deca0bdfe7dd2405` |
| EVR-P2-0005 | Register, all statuses, final state | 2026-12-21 03:59:45 | 140 | `6ce8a1e7f0e79a4a` |

Times come from the portal receipts and use the lab clock, which runs about three days behind the workstation date.

D01-D05 are the project pack documents: interested parties, governance chart, COBIT view, vendor offer and AI draft review.

## Main findings in the original register (EVR-P2-0001)

- The register holds 110 published, 28 draft and 2 obsolete records.
- **None of the 140 records shows an approver or a next review date**, so "published" does not prove approval.
- Four records have no owner: DMS-013, DMS-019, DMS-055 and DMS-111.
- DMS-008, DMS-048 and DMS-049 share one title. DMS-008 is a 2013 record; the others are 2022.
- DMS-100 referred to both obsolete records, DMS-021 and DMS-037.

`control.csv` records how the owners, shared title, obsolete records and references were repaired. RFC-P2-0011 to 0014 repeated earlier owner assignments and changed nothing. RFC-P2-0024 to 0027 repeated earlier archives and were rejected, so they are not in the change log.

## Core document set

| Purpose | Record | Status in EVR-P2-0005 |
|---|---|---|
| Scope, context and ISMS processes | DMS-111 | Published, v1.7 |
| Policy, roles and communication | DMS-050 | Published, v3.1 |
| Risk method | DMS-120 | Published, v1.1 |
| Statement of Applicability | DMS-090 | Published, v1.6 |
| Risk register and treatment plan | DMS-125 | Published, v3.6 |
| Objectives, monitoring and management review | DMS-055 | Published, v2.6 |
| Document and change control | DMS-030 | Published, v1.2 |
| Operational control | DMS-051 | Published, v1.3 |
| Competence and awareness | DMS-132 | Published, v1.7 |
| Internal audit | DMS-139 | Published, v2.7 |
| Corrective action | DMS-115 | Published, v2.3 |

These are chosen carriers. The template titles are generic and the export does not show document text, so each body still needs to be checked against its planned content. Publication does not prove that the text is complete.
