# First instinct: matrix rating (Task 0)

Written before requesting the 24-month SIEM export. These are my own ordinal judgements, not evidence.

## Source of the matrix

D01 (M2-3-D01, "Legacy 5 x 5 risk matrix") describes the method only: likelihood 1-5 x impact 1-5, multiplied. It contains no scenario scores, so the ratings below are my own use of that method. D01 states that it omits the reference period, scenario-level loss data and controls.

## Ratings

| Rank | Scenario | Likelihood (1-5) | Impact (1-5) | Score | Colour | Confidence |
|---|---|---|---|---|---|---|
| 1 | warehouse_ransomware | 3 | 5 | 15 | red | low |
| 2 | payment_outage | 3 | 4 | 12 | amber | medium |
| 3 | loyalty_credential_abuse | 4 | 3 | 12 | amber | low |
| 4 | gift_card_fraud | 3 | 3 | 9 | amber | medium |
| 5 | cloud_replica_exposure | 2 | 4 | 8 | amber | low |

Not ranked: supplier_incident (sixth scenario in the portal; I judged it lower than the five above).

Ties (score 12) were broken by impact.

## Why I rated this way

- Ransomware: one event could stop warehouse fulfilment during peak. Impact feels maximal, so the cell is red.
- Payment outage: checkout downtime has a direct revenue effect. D03 says payment hardening is only partially deployed.
- Loyalty credential abuse: D03 says anti-automation thresholds were tuned only on the primary storefront, so attempts feel frequent.
- Gift-card fraud and cloud replica exposure: plausible but I have no feel for frequency.

## Confidence

Overall low. The ratings rest on document wording (D01, D03) and general retail knowledge, not on event counts or euro losses. Likelihood has no stated reference period, so "3" does not mean any number of events per year.

## Where a money estimate might reverse my ranking

1. Ransomware (rank 1) could fall sharply if the 24-month data shows few or no realized events. A severe but rare event can have a lower expected annual loss than a moderate frequent one.
2. Cloud replica exposure (rank 5) could rise if realized events are frequent, because a low likelihood bin hides the actual count.
3. Loyalty abuse (rank 3) could fall if most attempts are blocked. Attempts are not losses.
4. Ties at score 12 have no financial meaning: 3 x 4 and 4 x 3 can be very different euro amounts.
