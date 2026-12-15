# Forecast: P4 treatment vs. loyalty credential stuffing

Prepared before the attack replay. Plan input: approved P4 fallback, funded set **T01 + T03 + T10** (EUR 315,000). Controls not in the funded set are treated as deferred and assumed **not** to operate.

> TODO: replace each "T0x" line with the exact control name and scope from P4 `../2x03_risk_treatment_plan/plan.md`.

## 1. How credential stuffing works (why controls differ)

Credential stuffing reuses username/password pairs leaked elsewhere. The attacker logs in with *valid* credentials, so a successful attempt looks like a normal sign-in. Only controls that act on the **sign-in step itself** (second factor, bot/rate limiting, breached-password checks) or on **detection of abnormal sign-in patterns** can change the outcome.

## 2. Forecast by control

| Funded control | Likelihood (stops logins?) | Impact (accounts / loss) | Detection | Forecast |
|---|---|---|---|---|
| T01 (TODO name) | TODO | TODO | TODO | If it is an authentication control (MFA / step-up), expect a large fall in compromised accounts; if it is not, no effect on likelihood. |
| T03 (TODO name) | TODO | TODO | TODO | If it is rate limiting / bot management, expect fewer attempts to succeed but not zero. |
| T10 (TODO name) | TODO | TODO | TODO | If it is monitoring / SIEM, expect shorter detection delay but no fewer attempts. |

## 3. Controls that cannot logically stop credential stuffing

- Backup and restore, patching of servers, endpoint antivirus, network segmentation and encryption at rest: the attacker never exploits a vulnerability or touches the server; the login is legitimate from the system's point of view.
- Security awareness training for staff: the reused passwords belong to **customers**, not employees.
- A raw failed-login count alert: it rises with legitimate peak traffic and cannot separate an attack from a busy season.

## 4. Expected outcome (stated before the run)

- Some accounts will still be compromised unless a funded control enforces a second factor for **all** loyalty sign-ins.
- Detection will depend on whether a rate-based KRI alert is live; the inherited SIEM rule (KRI-OLD-01, raw count, threshold 5,000) is not expected to fire on loyalty volumes.
- Loss is driven by compromised accounts (points theft, fraud handling, customer contact), not by the number of attempts.

## 5. What would change this forecast

- Evidence that MFA covers only some client populations (e.g. web but not mobile app).
- Evidence that a funded control was approved but not executed.
