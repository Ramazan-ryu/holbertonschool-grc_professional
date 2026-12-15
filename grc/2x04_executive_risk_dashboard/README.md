# 2x04 Executive Risk Dashboard - Oriana Retail Group (P5)

Role: cyber risk analyst / CRO presenting to the risk committee six weeks after the P4 treatment decision.
Lab: Service Desk Portal, project state P5. All data is fictional training data.

## Files and evidence sources

| File | Content | Evidence source |
|---|---|---|
| `README.md` | This inventory | - |
| `forecast.md` | Pre-attack prediction of how funded / deferred P4 controls affect likelihood, impact and detection | P4 `plan.md` (approved fallback T01 + T03 + T10) |
| `events.txt` | Attack run record: run ID, signed plan input hash, outcome, detection delay | `EVR-P5-0005`, run `RUN-P5-FCEB9199` |
| `2a-flag.txt` | Token issued by Check my lab for a population-complete sign-in export | Daily export 2027-01-01 to 2027-12-28 (passed Check my lab) |
| `register.csv` | P1 scenarios carried forward with P5 run/incident IDs, pre- and post-attack values | P1 `register.csv`, P3 ranges, P4 `plan.md`, `EVR-P5-0005` |
| `kri.csv` | KRI rates per season: numerator = failed sign-ins, denominator = failed + successful, rate x 100, unit percent. Off-peak = 2027-01 to 2027-09 (252 days), peak = 2027-10 to 2027-12 (84 days) | Daily export 2027-01-01 to 2027-12-28 (EVR-P5-0001) |
| `4-state-flag.txt` | Token for a CRO-approved, executed and triggering seasonal alert | RFC-P5-0007 (applied, post-check passed) |
| `4-values-flag.txt` | Token for KRI values matching the validator | `kri.csv` rates validated against the complete daily population (EVR-P5-0001) |
| `pack.md` | Board-level committee decision pack | All of the above |
| `answers.md` | Answers to the chair's questions | All of the above |
| `transfer.md` | Hospital ransomware KRI transfer (no Oriana evidence) | Working assumptions only |
| `audit.txt` | 12 internal-audit interview answers | All of the above |

## Evidence log (after lab reset at ~05:28 UTC, 2026-12-16)

| Reference | Source | Scope | Status |
|---|---|---|---|
| EVR-P5-0001 | Loyalty sign-ins | daily, failed + successful, 2027-01-01 to 2027-12-28, 336 rows (28 days per month), no rows flagged `is_generated_attack = yes` | Used: passed population-completeness check; basis of `kri.csv` |
| EVR-P5-0002 | Loyalty sign-ins | monthly, 2027-01 to 2027-12, 12 rows; totals match EVR-P5-0001 | Used as cross-check only (monthly hides daily variation) |
| EVR-P5-0003 | SIEM KRI definitions | KRI-OLD-01 raw failed count, threshold 5000, active; KRI-OLD-02 account incidents / total sign-ins, inactive | Used: old KRI uses no denominator |
| EVR-P5-0004 | SIEM alert trail | 16 events, 5 breaches (Jan, Apr x2, Jul, Oct); duplicate events Feb-May (E-013 to E-016) | Used: breaches contradict data, monthly failed count never exceeds 1,271 vs threshold 5,000; peak months Nov-Dec shown as normal |
| TODO | Attack simulation | re-run after reset; previous run RUN-P5-FCEB9199 (pre-reset) | TODO: re-request and cite new reference |
| RFC-P5-0001, 0002, 0005, 0006 | KRI alert change | rate basis, seasonal; CRO approved and applied | Failed post-check: peak threshold too high |
| RFC-P5-0003, 0004 | KRI alert change | rejected: no documented rollback plan | Not applied |
| RFC-P5-0007 | KRI alert change | rate basis, seasonal, off-peak 1.5 %, peak TODO %, CRO approved | Applied; post-check passed: peak event triggers; live state verified by Check my lab |

Pre-reset attempts (no longer on record in the portal): RFC at peak 3.0 % and RFC at peak 2.6 %, both applied, both failed the post-check.
