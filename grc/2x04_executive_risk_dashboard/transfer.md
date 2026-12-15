# Transfer: Ransomware KRIs for a Hospital

No Oriana evidence or identifiers are used. All values below are working assumptions until hospital data is obtained.

## 1. Business objectives

- Keep clinical systems (EHR, lab, imaging, pharmacy) available for patient care.
- Protect patient health records (confidentiality and integrity).
- Recover critical services within agreed clinical recovery times.
- Meet regulatory notification duties after a breach.

## 2. Working assumptions

- The hospital runs 24/7, but activity is seasonal (winter respiratory peak, holiday staffing dips) and weekly (lower weekend elective activity).
- Endpoint detection (EDR) and a SIEM exist and log consistently across sites.
- Backups exist for clinical systems, but restore testing is irregular.
- The accountable executive for clinical-system risk is the Chief Information Officer, with the Chief Medical Officer consulted on clinical impact; the Board risk committee sets appetite.

## 3. Scenario and measurement choices

### KRI 1: Ransomware precursor detection rate

| Element | Definition |
|---|---|
| Numerator | Endpoints with a confirmed ransomware precursor alert (e.g. credential dumping, mass file renames, shadow-copy deletion) |
| Denominator | Endpoints actively reporting to EDR in the same period |
| Time window | Weekly, rolling 4 weeks |
| Baseline | 12 months of weekly history, separate winter-peak and off-peak baselines (more devices and temporary staff in winter) |
| Threshold | Above the seasonal baseline's normal weekly maximum; to be set from history, not a fixed number |
| Owner | CISO (operation); CIO (accountable) |
| Escalation | Breach: incident response within 1 hour; two consecutive weeks: report to CIO |
| Committee decision on breach | Authorise emergency isolation of affected segments, even if it disrupts non-critical services |

### KRI 2: Backup restore readiness for critical clinical systems

| Element | Definition |
|---|---|
| Numerator | Critical clinical systems with a successful restore test within the last 90 days, completed inside the target recovery time |
| Denominator | All systems on the critical clinical system inventory |
| Time window | Monthly |
| Baseline | Operational, not seasonal; tested quarterly |
| Threshold | Below the board-approved minimum coverage |
| Owner | CIO |
| Escalation | Below threshold: CIO plan within 30 days; persistent: Board risk committee |
| Committee decision on breach | Fund restore testing or formally accept longer downtime for named systems |

### KRI 3: Exposure of remote-access and privileged accounts

| Element | Definition |
|---|---|
| Numerator | Remote-access and privileged accounts without MFA, or with unpatched remote-access gateways |
| Denominator | All remote-access and privileged accounts |
| Time window | Weekly |
| Baseline | Operational; should trend to zero |
| Threshold | Any increase over the previous week, or above the agreed residual percentage |
| Owner | CISO |
| Escalation | Weekly report to CIO; above tolerance: committee |
| Committee decision on breach | Mandate MFA by date or approve named exceptions with compensating controls |

## 4. Two facts to request before finalising

1. A complete 12-month EDR and SIEM export (all sites, all device types, both alerting and non-alerting endpoints) to set seasonal baselines and a real denominator.
2. The board-approved recovery time objectives and tolerated clinical downtime per critical system, with evidence of who approved them.
