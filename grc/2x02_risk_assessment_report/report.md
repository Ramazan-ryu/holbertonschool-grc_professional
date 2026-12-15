# Oriana Retail Group: cyber risk assessment in euros

Prepared for the CFO (D06), ten weeks before peak season. Status: **provisional**. See Limitations.

## 1. Answer to the CFO

The five scenarios that matter most in euros, ranked by modelled P90 annual loss:

| Rank | Scenario | Annual loss range (EUR) | P50 | P90 | Appetite status (2.5m P90) |
|---|---|---|---|---|---|
| 1 | payment_outage | 587,811 - 2,661,064 | 1.38m | 1.82m | below; candidate for breach, pending |
| 2 | cloud_replica_exposure | 474,397 - 2,412,395 | 1.21m | 1.61m | below |
| 3 | gift_card_fraud | 360,984 - 2,163,725 | 1.03m | 1.40m | below |
| 4 | warehouse_ransomware | 0 - 197,405 | 0.07m | 0.11m | below |
| 5 | loyalty_credential_abuse | 0 - 171,772 | 0.05m | 0.09m | below |

supplier_incident (0 - 274,304 EUR, P90 0.14m) was also assessed. On P90 it would rank 4th, above ransomware and loyalty, but only because it uses the full range of all services: there is no supplier loss data. I keep it outside the five and flag it as unquantified (see Assumptions).

## 2. Evidence

| ID | What it shows |
|---|---|
| EVR-P3-0008 | SIEM, 2025-01-01 to 2026-12-31, both dispositions, 6 scenarios, 240 rows, hash `84f8e164...67ac2fc`. Population-complete (lab check passed). |
| EVR-P3-0001 | Same source, default window 2026 only, 119 rows. Rejected: incomplete population. |
| EVR-P3-0012 | Control state: all 6 scenarios `partial`; coverage 45-80 percent. Same hash as EVR-P3-0003. |
| internal_loss_history.csv | 20 loss rows by service, 2024-01-30 to 2025-08-03; 14 verified, 6 estimated. |
| D01-D06 | Case documents. D05 (AI draft) is treated as a claim to test, not a source. |

### Blocked attempts versus realized incidents

| Scenario | Blocked (24m) | Realized (24m) | Joined to incident |
|---|---|---|---|
| payment_outage | 20 | 20 | 4 |
| gift_card_fraud | 20 | 20 | 4 |
| cloud_replica_exposure | 20 | 20 | 4 |
| warehouse_ransomware | 40 | 0 | 0 |
| loyalty_credential_abuse | 40 | 0 | 0 |
| supplier_incident | 40 | 0 | 0 |
| Total | 180 | 60 | 12 |

Blocked attempts are not losses. Counting them as realized would raise event counts four times (240 vs 60).

## 3. Method and workbook inputs

Frequency: realized events over 24 months, converted to a 90 percent Poisson interval per year (20 events gives 6.63 - 14.53 per year; 0 events gives 0 - 1.5 per year). Loss per event: min / median / max of the mapped service in `internal_loss_history.csv`. Annual loss range = low x low and high x high.

Simulation: `calibration_simulation_workbook.xlsx`, sheet `Distribution`, one scenario at a time, 1000 iterations, seed 27183. Full inputs, P50/P90/P95 and sensitivity runs are in `contrast.md`.

## 4. Assumptions

| Assumption | Effect if wrong |
|---|---|
| Realized = `successful_event` (60), not only incident-joined (12) | Using 12 would cut the three active scenarios' frequency by about 5 times |
| Service mapping: payment_outage = store_payments, gift_card_fraud = gift_cards, cloud_replica_exposure = ecommerce, loyalty = loyalty, warehouse = warehouse | The lab validator rejected the payment_outage loss interval, so this mapping may not match the reference |
| supplier_incident uses the full range of all services | No supplier loss data exists |
| Zero-realized scenarios: central 0.5 events per year | Any realized ransomware event would move that scenario up sharply |
| Losses from 2024-2025 apply to 2025-2026 events | No inflation or peak-season adjustment |

## 5. Control evidence (EVR-P3-0012)

| Scenario | State | Observed coverage | D03 statement |
|---|---|---|---|
| payment_outage | partial | 45% | Payment hardening partially deployed |
| loyalty_credential_abuse | partial | 52% | Anti-automation tuned only on primary storefront |
| gift_card_fraud | partial | 59% | - |
| warehouse_ransomware | partial | 66% | Recovery tested quarterly |
| cloud_replica_exposure | partial | 73% | - |
| supplier_incident | partial | 80% | Vendor-admin control documented, monitoring uneven |

The lowest coverage sits on the highest-exposure scenario (payment_outage).

## 6. Sensitivity and confidence

- Upper frequency bound is the most influential input: +50 percent moves payment_outage P90 from 1.82m to 2.44m EUR, close to appetite.
- Seed choice moves P90 by under 1 percent.
- Confidence: medium for the three scenarios with realized events; low for the three with none.

## 7. Owners and decisions needed before peak

No document in the pack or the portal names risk owners or a delegation of authority. I therefore propose owners by function; acceptance must be made by whoever holds documented delegation. As the analyst, I do not accept any residual risk.

| Scenario | Proposed owner | Decision needed |
|---|---|---|
| payment_outage | Head of Payments / CFO | Fund completion of payment hardening; confirm the loss reference; escalate if P90 above 2.5m is confirmed |
| cloud_replica_exposure | Head of Cloud / CTO | Investigate 20 realized events; raise coverage from 73% |
| gift_card_fraud | Head of Retail Operations | Review gift-card fraud controls before peak |
| warehouse_ransomware | Head of Logistics | Keep quarterly recovery tests; no extra pre-peak spend indicated by the data |
| loyalty_credential_abuse | Head of Digital | Extend anti-automation beyond the primary storefront |

## 8. What D05 (AI draft) gets wrong

- A red cell does not prove annual losses above 5m EUR: the highest modelled P90 is 1.82m.
- "Every incident in a partial SIEM export is a successful attack" ignores 180 blocked attempts.
- The 6.8m EUR loss event does not appear in `internal_loss_history.csv` (maximum 183,130 EUR); it is not used.

## 9. Limitations (must be disclosed before a board decision)

1. Estimates are provisional: no verified calibration outcomes, no validated loss reference per scenario, no SME-approved ranking.
2. The lab validator rejected my per-event loss interval for payment_outage; `3-flag.txt` was not earned.
3. Loss data is per service, not per scenario, and has no incident IDs.
4. The workbook applies one severity draw to all events in a year, which widens the tail.
5. No risk owner or delegation document is available.

## 10. What would change the recommendation

- A verified payment_outage loss reference above about 250k EUR per event would likely push its P90 over 2.5m EUR and require escalation.
- Any realized ransomware event in the next export would move warehouse_ransomware up the ranking.
