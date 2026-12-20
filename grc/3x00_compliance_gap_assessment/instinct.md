# Harborline obligation hypotheses

## Starting position — recorded before opening the evidence pack

The entries below are falsifiable hypotheses, not legal conclusions. They record my initial position before reviewing Harborline evidence.

| # | Potential obligation source | Expected owner | Possible conflict | Verification question |
|---|---|---|---|---|
| 1 | Client contract incident-notification clause | Harborline service-delivery lead | A contractual notice clock may have a different trigger, recipient, or deadline from a statutory reporting clock. | What exact clause defines the event that starts the clock, the notice recipient, and the deadline? |
| 2 | Client backup, restore, and patch commitments | Harborline service-delivery owner | A central policy or summary may be treated as proof even when client-specific jobs have failed or lack test evidence. | Which dated records show backup, restore-test, and patch status for each contracted client environment? |
| 3 | NIS2 management-body duties | Harborline management body, if Harborline is in scope | Management approval and oversight may be assumed from delegated security work without evidence of management involvement. | What establishes whether Harborline is an in-scope entity, and what records show management approval and oversight? |
| 4 | NIS2 cybersecurity risk-management measures | Harborline security owner, if Harborline is in scope | A control framework or certificate may be treated as proof that specific statutory measures are operating. | Which risk-management measures apply to Harborline, and what operating records show they are implemented? |
| 5 | NIS2 significant-incident reporting | Harborline incident lead, if Harborline is in scope | A customer contract notice may be treated as equivalent to a statutory significant-incident report despite different triggers and recipients. | What event meets the statutory significance test, when did the entity become aware, and which recipient and reporting stages apply? |
| 6 | GDPR processor security and breach-assistance duties | Harborline privacy lead as processor, if Harborline processes customer personal data | Processor notice to a controller may be confused with the controller’s separate supervisory-authority notification duty. | For each service, who is controller and processor, what personal data is processed, and what does the DPA require after a breach? |

## Evidence-change notes — added after reviewing the pack

The contract and regulatory documents confirmed that these hypotheses needed to be assessed separately: Northstar has a 24-hour confirmed-material-impact notice clause; Cedarfield has a one-business-day suspected-compromise escalation clause; the in-scenario regulatory brief identifies Harborline as an important entity; and the supplied Northstar DPA identifies Northstar as controller and Harborline as processor.

The supplied RMM evidence also revealed enabled local administrator accounts without enforced MFA that are absent from the IDP inventory. Backup evidence includes failed jobs and records with no last restore-test date. These findings change the assessment priorities, but do not by themselves establish that the relevant legal or contractual duties have been met.
