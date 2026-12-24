# P2 submission map: Harborline ISMS documentation

This file lists the 11 files in `grc/3x01_isms_documentation/`. For each one it gives the task, the source and what the file cannot prove. Harborline is a fictional training company.

**How to read DMS facts:** this README does not show the live DMS. Every DMS fact in these files comes from an export or change receipt and is true only for the time on that receipt. The receipts are held in the lab portal, not in this repository.

## Repository outputs

| # | File | Task | Purpose | Source | Evidence limitation |
|---|---|---|---|---|---|
| 1 | `README.md` | All tasks | Maps files to tasks and sources | The other ten files and the receipts below | An index only; it proves nothing by itself |
| 2 | `instinct.md` | Task 0 | Twenty provisional keep, merge or archive choices | General ISO/IEC 27001 knowledge; EVR-P2-0001 for the later comparison only | Drafted with AI assistance after the exports were downloaded, so it cannot prove an earlier guess |
| 3 | `docmap.csv` | Task 2 | Maps clauses 4-10 to document IDs and separates required from optional items | EVR-P2-0005, EVR-P2-0002, EVR-P2-0003, D01-D05 | Exports show titles and metadata, not document text, so the content of each DMS document is unverified |
| 4 | `2a-flag.txt` | Task 2 | Holds one token, for the document map check | Copied from Check my lab after `docmap.csv` was submitted | The token cannot be checked from this repository, and it does not show that the mapped documents are complete |
| 5 | `policy.md` | Task 4 | Information security policy text | P1 `scope.md`, D01, D02, EVR-P2-0005 | CEO endorsement is not evidenced; the text has not been compared with P1 `scope.md` or with the text held in DMS-050 |
| 6 | `objectives.md` | Task 5 | Seven measurable objectives | EVR-P2-0001 for baselines, EVR-P2-0005 for the latest result | The five control-effectiveness objectives have no operating data and are marked "not measured" |
| 7 | `isms.drawio` | Task 6 | Model of the ISMS processes and their links | D02, D03, `docmap.csv` | Shows the intended design, not evidence that the processes operate |
| 8 | `control.csv` | Task 7 | Log of 23 applied DMS requests | RFC-P2-0001 to RFC-P2-0023 | Copied from the receipts; P2 applies edits at once, so the receipts do not show a separate approval step |
| 9 | `7a-flag.txt` | Task 7 | Holds one token, for the clean-register check | Copied from Check my lab after the changes in `control.csv` | Reflects the register when checked; it cannot be checked from this repository and does not cover later edits |
| 10 | `transfer.md` | Task 8 | Ten-document decision for an invented 40-person firm | Assumptions stated in the file | No system, register or export from that firm was examined |
| 11 | `audit.txt` | Task 9 | Evidence trail, with gaps and open questions | The files above and the receipts below | Describes the state in EVR-P2-0005 only; missing evidence is listed in its sections 7 and 8 |

`2a-flag.txt` and `7a-flag.txt` are separate files for separate checks. Neither token replaces the other.

## Receipts cited

| Receipt | What it records | Created (UTC, portal clock) | Rows |
|---|---|---|---|
| EVR-P2-0001 | Document register, all statuses, before changes | 2026-12-21 03:27:13 | 140 |
| EVR-P2-0002 | AI-generated draft claims | 2026-12-21 03:27:19 | 3 |
| EVR-P2-0003 | Vendor clause mapping (legacy) | 2026-12-21 03:27:24 | 7 |
| EVR-P2-0004 | Document register, all statuses, after clean-up | 2026-12-21 03:42:50 | 140 |
| EVR-P2-0005 | Document register, all statuses, after publication | 2026-12-21 03:59:45 | 140 |
| RFC-P2-0001 to RFC-P2-0023 | Applied DMS requests, one receipt for each row of `control.csv` | 2026-12-21 03:40:09 to 03:56:49 | 23 |

The portal clock runs about three days behind the workstation date.

SHA-256 values for comparing a register export with its portal receipt:

- EVR-P2-0001: `88ce8e29dd626053252c07f789e0c96b2c7e8d7e232a64d378c4f492f27a8d10`
- EVR-P2-0004: `deca0bdfe7dd2405e94f092ef7a14cb7d9f455749d4f2325e830efbaa78b1413`
- EVR-P2-0005: `6ce8a1e7f0e79a4ab58884fa1ab174480b96958203b672b835e700be991cd2cf`

## Other sources

- **P1 `scope.md`:** the scope from the previous project. It is not included in this folder.
- **D01-D05:** documents in the project pack: interested parties (D01), governance chart (D02), COBIT view (D03), vendor offer (D04) and AI draft review (D05).

## How to verify this submission

1. Open each receipt by its ID in the lab portal and compare it with the file that cites it.
2. Compare each row of `control.csv` with its RFC receipt.
3. Run Check my lab and compare the two issued tokens with the two flag files.

These steps need the original lab VM. Restarting P2 in Lab settings clears its edits, so the RFC receipts and the clean-register result may no longer be reproducible after that.
