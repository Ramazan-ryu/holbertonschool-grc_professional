# Transfer: Ransomware KRIs for a Hospital

A hospital wants ransomware KRIs. This applies the Oriana method (rate with a real denominator, seasonal or operational baseline, owner, threshold, escalation, committee decision) to a new organization. No Oriana records, identifiers or lab data are used. Every number below is a **working assumption** to be replaced by hospital data.

## 1. Business objectives

- Keep clinical systems (electronic health record, laboratory, imaging, pharmacy) available for patient care 24/7.
- Protect the confidentiality and integrity of patient records.
- Restore critical clinical services within agreed recovery times.
- Meet breach-notification duties to the health regulator and data protection authority.

## 2. Unverified working assumptions

| # | Assumption | Why it matters | How to verify |
|---|---|---|---|
| A1 | EDR agents report from all clinical and administrative endpoints across all sites | Defines the denominator | Asset inventory vs EDR console count |
| A2 | Activity has a winter peak (more devices, temporary staff, agency logins) and a weekly cycle (fewer elective procedures at weekends) | Defines the baseline periods | 12 months of weekly endpoint and login counts |
| A3 | Medical devices that cannot run EDR are listed separately | They are outside the KRI 1 denominator and need their own measure | Medical device register |
| A4 | Backups exist for all critical clinical systems; restore tests are irregular | Drives KRI 2 | Restore-test records |
| A5 | The CIO is accountable for clinical IT risk; the board risk committee sets appetite | Defines ownership and escalation | Delegation of authority document |

## 3. Main indicator: ransomware precursor rate

| Element | Definition |
|---|---|
| Ransomware scenario | Attacker gains a foothold, steals credentials, disables backups and encrypts clinical systems |
| Indicator | Percentage of reporting endpoints with at least one confirmed ransomware precursor alert (credential dumping, mass file renames or encryption behaviour, shadow-copy deletion, disabling of EDR) |
| Numerator | Distinct endpoints with a **confirmed** (triaged, not false-positive) precursor alert in the period |
| Denominator | Distinct endpoints actively reporting to EDR in the same period (not total licences, not alerting endpoints only) |
| Time period | Weekly, Monday to Sunday, reported as a rolling 4-week view |
| Operational baseline | 12 months of weekly history, split into winter peak (assumed December to March) and rest of year (A2) |
| Threshold | Off-peak and winter thresholds set just above each season's normal weekly maximum; any single endpoint with confirmed encryption behaviour is an immediate breach regardless of rate |
| Impact if the risk materialises | Clinical systems unavailable, procedures and admissions diverted, delayed diagnoses, patient record exposure, regulatory notification |
| Owner | CISO operates the indicator; CIO is accountable |
| Breach action | Incident response within 1 hour; isolate affected endpoints and segment; check backup integrity; notify the CIO the same day |
| Escalation | Two consecutive weekly breaches, or any confirmed encryption: CIO informs the Chief Medical Officer and the board risk committee chair within 24 hours |
| Committee decision triggered | Authorise emergency network isolation of affected clinical segments even if non-critical services are disrupted, and fund additional containment capacity |

## 4. Supporting indicators

### KRI 2: Restore readiness of critical clinical systems

| Element | Definition |
|---|---|
| Numerator | Critical clinical systems with a successful restore test in the last 90 days, completed within the target recovery time |
| Denominator | All systems on the critical clinical system inventory |
| Time period | Monthly |
| Baseline | Operational target, not seasonal |
| Threshold | Below the board-approved minimum coverage (to be set by the board) |
| Impact | Longer outage of patient-care systems after an attack |
| Owner | CIO |
| Breach action | CIO remediation plan with dates within 30 days; second consecutive breach goes to the risk committee |
| Committee decision triggered | Fund restore testing, or formally accept longer downtime for named systems |

### KRI 3: Privileged and remote-access accounts without MFA

| Element | Definition |
|---|---|
| Numerator | Privileged and remote-access accounts without enforced MFA |
| Denominator | All privileged and remote-access accounts |
| Time period | Weekly |
| Baseline | Operational; should trend toward zero |
| Threshold | Any week-on-week increase, or above the agreed residual percentage |
| Impact | Main entry route for ransomware operators |
| Owner | CISO |
| Breach action | Disable or enforce MFA on new accounts within 5 working days |
| Committee decision triggered | Mandate MFA by a fixed date, or approve named exceptions with compensating controls |

## 5. Why a rate and a baseline, not a raw count

More endpoints and more temporary staff in winter produce more alerts even with no extra attack activity. A raw alert count would rise every winter and cause false alarms; the rate per reporting endpoint, compared with the matching seasonal baseline, separates real deterioration from volume.

## 6. Facts to request before recommending risk acceptance

1. **A complete 12-month EDR and SIEM export** covering all sites and device types, with both alerting and non-alerting endpoints, so the denominator and the seasonal baselines are real rather than assumed.
2. **The board-approved recovery time objective and tolerated clinical downtime for each critical system**, with the record of who approved them, so restore readiness and acceptance can be tested against an authorised limit.
3. **The latest restore-test results for the electronic health record and laboratory systems**, including date and achieved recovery time, because acceptance without them relies on an untested assumption (A4).
