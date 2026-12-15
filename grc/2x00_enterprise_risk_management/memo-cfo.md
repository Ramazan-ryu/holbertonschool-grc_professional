# Memo: response to the CFO's objection that the impact scale is too abstract

**To:** CFO, Oriana Retail Group
**From:** CRO
**Date:** 2026-12-15
**Re:** Making the risk ratings reproducible in euros and operational units

## 1. Your objection is right about the old register

"Cyber attack: High" cannot be reproduced, priced or owned. The proposed scale (`criteria.csv`) replaces it with five impact bands (I1–I5). Each band is defined in euros of net loss per event, plus operational anchors: minutes of payment outage, customer records exposed, hours of fulfilment stoppage, and recovery or notification obligations. It also has five likelihood bands (L1–L5), expressed as a probability over a 12-month forward horizon. A finance reviewer can recompute any rating from our exports without asking us.

Scale conventions:

- **Measurement period:** a loss is counted over 30 days after detection for I1–I3, 90 days for I4 and 12 months for I5.
- **Peak and off-peak:** peak runs from 15 November to 31 December. The band thresholds stay the same in peak; what changes is the euro value of an outage, which uses peak-hour revenue. Until POS data is supplied, peak hourly revenue is assumed to be 2x off-peak.
- **Rating:** the impact band multiplied by the likelihood band. 1–4 is Low, 5–9 Medium, 10–15 High and 16–25 Critical.

## 2. Worked example A: INH-05, phishing leading to back-office fraud

Source: incident history export **EVR-P1-0004** (22 rows, 2024-01-01 to 2025-12-31, population hash `32e5d3c8…1ff4`).

| Step | Calculation | Result |
|---|---|---|
| Filter `category = phishing` | INC-002, 006, 010, 014, 018, 022 | 6 events |
| Total recorded impact | 4,000 + 12,000 + 20,000 + 28,000 + 36,000 + 44,000 | **EUR 144,000** |
| Frequency | 6 events / 2 years | 3 per year, so **L5** (≥ 1 per year) |
| Largest single event | INC-022 | EUR 44,000, so **I2** (EUR 10,000–49,999) |
| Rating | I2 × L5 | **10 = High** |

**Sensitivity:** each recorded phishing loss is EUR 8,000 higher than the one before. If that trend continues, the next event would be about EUR 52,000, which crosses into I3 (rating 15, still High). The rating doesn't change, but the trend shows the rising cost.

## 3. Worked example B: INH-07, store network outage stopping card payments

Source: **EVR-P1-0004** for incidents; **EVR-P1-0003** for the assets (ORI-CMDB-015, ORI-CMDB-019).

| Step | Calculation | Result |
|---|---|---|
| Filter `category = network` | INC-003, 007, 011, 015, 019 | 5 events |
| Total recorded impact | 6,000 + 14,000 + 22,000 + 30,000 + 38,000 | **EUR 110,000** |
| Frequency | 5 events / 2 years | 2.5 per year, so **L5** |
| Off-peak impact | Largest event EUR 38,000 | **I2**, rating I2 × L5 = **10 High** |
| Peak impact | Criterion: 1–4 h of card authorisation lost across > 25% of stores | **I3**, rating I3 × L5 = **15 High** |

The rating is High under both assumptions, so the decision to treat does not depend on the peak assumption. The size of the euro exposure does depend on it.

## 4. Evidence I still lack

1. **Peak and off-peak revenue per hour, by channel**, from POS and e-commerce data. This is needed to convert outage hours into euros.
2. **The D05 authority annex.** It sets the numeric threshold between Retail operations director acceptance and CFO escalation, and it was not in the handover pack. I have proposed I4 (EUR 250,000) as the escalation point until the annex is supplied.
3. **A cost breakdown of the recorded incidents.** I need to know whether staff time, chargebacks and recovery spend are included in `impact_eur`.
4. **An incident gap in the 2025 history.** The export covers events up to 2025-12-31, but the last recorded event is 2025-09-30 (INC-022). I need to know whether Q4 2025, a peak quarter, really had no incidents or whether recording stopped.
5. **The number of loyalty customer records**, including the records in the unmanaged replica ORI-CL-014. This decides between I4 and I5 for INH-04 and DIS-01.
6. **Restore-test evidence and payment-supplier SLAs.** INH-08 and INH-10 are rated without them, and those ratings are conditional.

## 5. Proposed meeting decisions

1. **Adopt `criteria.csv` provisionally** for Q1 2027. Finance supplies items 1–3 by 2027-01-31, and the band boundaries are re-tested then. You can challenge any boundary by putting the source figure that should replace it (for example, annual revenue, so a band can be expressed as a percentage) next to the current anchor in `criteria.csv`.
2. **Escalate the two Critical inherent risks**, INH-04 (loyalty data) and DIS-01 (unmanaged loyalty replica), to CFO-level ownership now.
3. **Set a date for DIS-01.** By 2027-01-15, either the replica is moved into a managed account or deleted, or it goes to the Risk committee as an appetite exception. Operational roles cannot accept it.
