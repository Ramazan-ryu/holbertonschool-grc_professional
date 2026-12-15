# Matrix versus money (Task 5)

## Inputs

- Matrix ranks: my own ratings in `instinct.md` (D01 supplies the method but no scores).
- Event frequency: EVR-P3-0008 (SIEM, 2025-01-01 to 2026-12-31, 240 rows, both dispositions, 6 scenarios, hash `84f8e164...67ac2fc`).
- Realized = `event_type = successful_event` (60 events). Blocked attempts (180) are excluded from frequency.
- Loss per event: min / median / max of `data/internal_loss_history.csv` for the mapped service (see `report.md`, Assumptions).
- Model: `data/calibration_simulation_workbook.xlsx`, sheet `Distribution`, one scenario at a time, 1000 iterations (B6), seed 27183 (B21).

## Workbook runs (one scenario at a time)

| Scenario | Events/yr min / central / max (B7 / B2 / B8) | Loss/event low / mode / high EUR (B3 / B4 / B5) | P50 (B15) | P90 (B16) | P95 (B17) |
|---|---|---|---|---|---|
| payment_outage | 6.63 / 10 / 14.53 | 88,695 / 135,913 / 183,130 | 1,383,992 | 1,821,732 | 1,953,198 |
| cloud_replica_exposure | 6.63 / 10 / 14.53 | 71,582 / 118,800 / 166,017 | 1,207,847 | 1,608,826 | 1,743,480 |
| gift_card_fraud | 6.63 / 10 / 14.53 | 54,469 / 101,687 / 148,904 | 1,032,627 | 1,402,646 | 1,537,091 |
| warehouse_ransomware | 0 / 0.5 / 1.5 | 37,356 / 84,574 / 131,791 | 70,616 | 105,903 | 113,466 |
| loyalty_credential_abuse | 0 / 0.5 / 1.5 | 20,243 / 67,461 / 114,678 | 53,503 | 88,790 | 96,353 |

All percentiles are conditional on these assumptions and are illustrative, not verified forecasts.

## Sensitivity (one assumption at a time, P90)

| Scenario | Base P90 | Max events x 1.5 | Seed 1 instead of 27183 |
|---|---|---|---|
| payment_outage | 1,821,732 | 2,442,346 | 1,812,034 |
| cloud_replica_exposure | 1,608,826 | 2,150,415 | 1,611,999 |
| gift_card_fraud | 1,402,646 | 1,871,802 | 1,406,715 |
| warehouse_ransomware | 105,903 | 150,250 | 105,909 |
| loyalty_credential_abuse | 88,790 | 116,024 | 88,796 |

The upper frequency bound moves P90 by about 34 percent; the seed moves it by under 1 percent.

## Rank comparison

| Scenario | Matrix rank | Money rank (P90) | Change |
|---|---|---|---|
| warehouse_ransomware | 1 | 4 | down 3 |
| payment_outage | 2 | 1 | up 1 |
| loyalty_credential_abuse | 3 | 5 | down 2 |
| gift_card_fraud | 4 | 3 | up 1 |
| cloud_replica_exposure | 5 | 2 | up 3 |

## Material reversals supported by the data

1. **Warehouse ransomware: matrix 1 to money 4.** The red cell came from impact alone. EVR-P3-0008 has 40 ransomware events in 24 months and all 40 are blocked attempts; zero realized. The P90 of about 0.11m EUR rests only on an assumed frequency of at most 1.5 events per year.
2. **Cloud replica exposure: matrix 5 to money 2.** Likelihood bin 2 hid 20 realized events in 24 months (about 10 per year). Frequency, not impact, drives its exposure.

Other moves (payment, gift card, loyalty) also change order, but by smaller steps. The reversal count depends on my own matrix ratings, because D01 supplies no reference scores.

## Appetite comparison (D02: P90 annual loss above 2.5m EUR must be escalated)

- No scenario breaches 2.5m EUR at base inputs. The highest is payment_outage at 1.82m EUR.
- payment_outage comes within 0.06m EUR of the threshold when its upper frequency bound is raised by 50 percent (2.44m EUR).
- **Status: no verified breach; payment_outage is the candidate, pending.** I cannot confirm a breach without a validated loss reference for payment_outage: the lab validator rejected the store_payments loss interval from `internal_loss_history.csv`.

## Model limitations

- One loss-per-event draw is applied to all events in a year (`Simulation!E = D x F`). This makes the tail wider than a compound model.
- Loss data is per service, not per scenario, and covers 2024-01 to 2025-08 with no incident IDs.
- Three scenarios have zero realized events; their frequency is an assumption.
- D02 marks the 2.5m EUR threshold as an authored scenario input.

## Business decision that could change

A colour-based plan would fund ransomware hardening first. The money view points pre-peak spending at payment hardening (D03: partially deployed; EVR-P3-0012: 45 percent coverage, the lowest) and at cloud replica exposure. If the payment_outage loss reference turns out higher than my interval, payment_outage could cross appetite and require committee escalation before peak.
