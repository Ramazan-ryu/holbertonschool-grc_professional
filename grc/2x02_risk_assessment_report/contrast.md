# Matrix versus money (Task 5)

All figures below are **estimates** built from cited sources. Nothing here is a verified forecast or a reference answer.

## 1. Same five scenario IDs

The same five scenario IDs are used in `instinct.md`, `ranges.csv` and this file:

`warehouse_ransomware`, `payment_outage`, `loyalty_credential_abuse`, `gift_card_fraud`, `cloud_replica_exposure`

(`supplier_incident` is the sixth portal scenario; it is not ranked here.)

## 2. Source chain for every euro range

| Scenario | Frequency source (24 months, realized only) | Loss-per-event source | Euro range used |
|---|---|---|---|
| payment_outage | SIEM export EVR-P3-0008: 20 `successful_event` rows | `internal_loss_history.csv`, service `store_payments`: LOSS-005, -010, -015, -020 | `ranges.csv` row payment_outage |
| cloud_replica_exposure | EVR-P3-0008: 20 rows | service `ecommerce` (mapping is my assumption): LOSS-004, -009, -014, -019 | `ranges.csv` row cloud_replica_exposure |
| gift_card_fraud | EVR-P3-0008: 20 rows | service `gift_cards`: LOSS-003, -008, -013, -018 | `ranges.csv` row gift_card_fraud |
| warehouse_ransomware | EVR-P3-0008: 0 realized (40 blocked, excluded) | service `warehouse`: LOSS-002, -007, -012, -017 | `ranges.csv` row warehouse_ransomware |
| loyalty_credential_abuse | EVR-P3-0008: 0 realized (40 blocked, excluded) | service `loyalty`: LOSS-001, -006, -011, -016 | `ranges.csv` row loyalty_credential_abuse |

Frequency interval: 90 percent Poisson interval per year from the realized count (20 events → 6.63–14.53 / yr). For zero realized events, I **assume** 0.05–1.5 / yr; this is an estimate, not an observation.
Loss interval: lowest and highest `loss_eur` of the listed loss rows.
Annual range: frequency low × loss low, and frequency high × loss high.

## 3. Matrix ordering versus documented euro ranges

| Scenario | Matrix rank (`instinct.md`) | Matrix colour | Annual loss range, EUR (`ranges.csv`) | Money rank (by range high) |
|---|---|---|---|---|
| warehouse_ransomware | 1 | red | 1,868 – 197,405 | 4 |
| payment_outage | 2 | amber | 587,811 – 2,661,064 | 1 |
| loyalty_credential_abuse | 3 | amber | 1,012 – 171,772 | 5 |
| gift_card_fraud | 4 | amber | 360,984 – 2,163,725 | 3 |
| cloud_replica_exposure | 5 | amber | 474,397 – 2,412,395 | 2 |

### Reversals supported by the cited data

1. **warehouse_ransomware: matrix 1 → money 4.** Its red cell came from impact alone. EVR-P3-0008 shows no realized ransomware event in 24 months, so its euro range rests on an assumed frequency.
2. **cloud_replica_exposure: matrix 5 → money 2.** A likelihood score of 2 hid 20 realized events in 24 months.

The ranges of payment_outage, cloud_replica_exposure and gift_card_fraud overlap, so their order among themselves is not certain. The gap between these three and the two zero-event scenarios is large and does not depend on the overlap.

## 4. Illustrative simulation (labelled estimate)

To compare against the board appetite (D02: escalate if modelled P90 annual loss exceeds €2.5m), I ran the course workbook **one scenario at a time**. These outputs are **model estimates conditional on the inputs above**, not observed losses and not a reference value.

Workbook settings: `Distribution` sheet; frequency min / most likely / max in B7 / B2 / B8; loss low / mode / high in B3 / B4 / B5 (mode = median of the cited loss rows); iterations B6 = 1000; seed B21 = 27183.

| Scenario | Modelled P90, EUR (workbook B16) | Status against €2.5m |
|---|---|---|
| payment_outage | ≈ 1.82m | below; closest to threshold |
| cloud_replica_exposure | ≈ 1.61m | below |
| gift_card_fraud | ≈ 1.40m | below |
| warehouse_ransomware | ≈ 0.11m | below |
| loyalty_credential_abuse | ≈ 0.09m | below |

Sensitivity, one input at a time: raising the maximum frequency by 50 percent moves the payment_outage estimate to about €2.44m. Changing the seed moves it by under 1 percent.

**Appetite status: no breach established; payment_outage is the candidate, pending verification.** These estimates cannot confirm or rule out a breach until the per-scenario loss inputs are validated by an approved source.

## 5. Limitations

- Losses are recorded per service, not per scenario; the scenario-to-service mapping is my assumption.
- Three of the five scenarios have zero realized events; their frequency is assumed.
- The workbook applies one loss draw to all events in a year, which widens the upper tail.
- Matrix ranks are my own (D01 provides the method but no scores).

## 6. Business decision that could change

A colour-based plan would fund ransomware first. The euro ranges point pre-peak spending at payment hardening (D03: partially deployed; control-state export: 45 percent coverage, the lowest) and at cloud replica exposure. If a validated loss source raises payment_outage per-event losses, it may cross the appetite and need committee escalation before peak.
