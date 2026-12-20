# Starting obligation hypotheses

These six falsifiable hypotheses were recorded before opening the Harborline evidence pack. They are investigation starting points, not legal conclusions.

| # | Potential obligation source | Expected owner | Possible conflict | Testable verification question |
|---|---|---|---|---|
| 1 | Northstar Annex S §6.1 incident notice | Harborline Director of Service Delivery | The contractual confirmed-impact trigger and 24-hour clock may differ from statutory incident reporting. | Does the signed clause require notice within 24 hours after Harborline determines a confirmed incident materially affected Northstar managed-service data? |
| 2 | Cedarfield Schedule S §9 incident escalation | Harborline Service Delivery Owner | A suspected compromise and one-business-day escalation may be confused with a confirmed-impact or statutory significant-incident trigger. | Does the schedule require suspected service compromise to be escalated to Cedarfield’s security contact within one business day? |
| 3 | Client backup, restore and patch duties | Harborline Service Delivery Owner | Central policies may be cited even when client-specific jobs fail, restore tests are missing or patch evidence is incomplete. | Which client-scoped job records, restore tests and patch-aging records show each contracted system’s status? |
| 4 | NIS2 management-body duties, Article 20 | Harborline management body | Management approval and oversight may be assumed from delegated security work or an ISO certification plan. | Does the regulatory brief place Harborline in scope, and what records demonstrate management approval, oversight and training? |
| 5 | NIS2 risk-management and incident-reporting duties, Articles 21 and 23 | Harborline security owner and incident lead | Customer contract notices may be treated as equivalent to NIS2 duties, though scope, trigger, recipient and reporting stages differ. | What evidence establishes Harborline’s in-scenario role and the incident criteria, awareness time, recipients and statutory reporting steps? |
| 6 | GDPR processor duties, Articles 28, 32 and 33 | Harborline as processor; Northstar as controller under the supplied DPA | Processor-to-controller escalation may be confused with a controller’s conditional supervisory-authority notification. | What processing and DPA clauses apply, and are processor assistance, security and breach-escalation duties separately evidenced? |

## Evidence-change notes

After reviewing the pack, D01 and D02 confirmed the client-contract clauses; D06 stated Harborline is an important entity for this fictional exercise; D07 named Northstar as controller and Harborline as processor. EVR-P1-0001.csv and EVR-P1-0002.csv show five enabled local administrators without enforced MFA who are absent from the IDP export. EVR-P1-0003.csv shows two failed backup jobs and four records with `lastTest=none`. These findings changed the investigation priorities but do not, by themselves, establish legal conclusions or remediation.
