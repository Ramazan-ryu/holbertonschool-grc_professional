# Starting obligation hypotheses (before evidence review)

These are falsifiable hypotheses, not legal conclusions. The starting positions were recorded before opening the Harborline evidence pack.

| # | Potential obligation source | Expected owner | Possible conflict | Verification question |
|---|---|---|---|---|
| 1 | Northstar Annex S §6.1 incident notice | Harborline Director of Service Delivery | Contract notice may have a different trigger and recipient from statutory reporting. | Does the clock start when Harborline determines a confirmed incident materially affected Northstar managed-service data? |
| 2 | Cedarfield Schedule S §9 incident escalation | Harborline Service Delivery | Suspected compromise may be confused with confirmed impact or a significant statutory incident. | What event counts as suspected service compromise, and is escalation evidenced? |
| 3 | Client backup and patch commitments | Harborline Service Delivery | Central policy may be cited despite client-level failed jobs, untested backups, or patch gaps. | Which scoped records and receipts establish each client system’s backup, restore, and patch status? |
| 4 | NIS2 management and security duties (Arts. 20–21) | Harborline management body and security owner | Certification or a customer contract does not prove statutory measures operate. | What does the regulatory brief say about scope, and what evidence shows approval and operating measures? |
| 5 | NIS2 incident reporting (Art. 23) | Harborline incident lead | Contract notice may be treated as equivalent to staged NIS2 reporting. | What event meets the NIS2 significant-incident criteria, and when did Harborline become aware? |
| 6 | GDPR processor duties (Arts. 28, 32–33) | Harborline as processor; Northstar as controller under the supplied DPA | Processor notice to the controller may be confused with the controller’s authority notification. | What processing and DPA terms apply, and how are the separate notice duties evidenced? |

## Evidence-change log

The pack confirms Northstar Annex S §§4.2, 6.1 and 8.2; Cedarfield Schedule S §§3, 7 and 9; and Harborline’s in-scenario NIS2 important-entity and processor roles. RMM evidence identifies five enabled local administrators without enforced MFA, absent from the IDP inventory. Backup evidence identifies two failed jobs and four records with `lastTest=none`. See `obligations.csv`, `gaps.csv`, and `audit.txt`.
