# First instinct: matrix rating (Task 0)

**Status: PROVISIONAL.** All five ratings below are provisional first-instinct estimates, written before requesting the 24-month SIEM export. They are my own ordinal judgements, not evidence, and will be tested against event counts and euro loss ranges in later tasks.

## Sources

- D01 (M2-3-D01, "Legacy 5 x 5 risk matrix"): supplies the method only (likelihood 1-5 x impact 1-5, multiplied). It contains no scenario scores, so the ratings are my own use of that method. D01 states that it omits the reference period, scenario-level loss data and controls.
- D03 (M2-3-D03, "Controls and effectiveness briefing"): control statements used for likelihood.
- No SIEM, incident or loss data was used.

## Provisional ratings

| Rank | Scenario | Likelihood (1-5) | Impact (1-5) | Score | Colour | Status | Confidence |
|---|---|---|---|---|---|---|---|
| 1 | warehouse_ransomware | 3 | 5 | 15 | red | provisional | low |
| 2 | payment_outage | 3 | 4 | 12 | amber | provisional | medium |
| 3 | loyalty_credential_abuse | 4 | 3 | 12 | amber | provisional | low |
| 4 | gift_card_fraud | 3 | 3 | 9 | amber | provisional | medium |
| 5 | cloud_replica_exposure | 2 | 4 | 8 | amber | provisional | low |

Ties (score 12) were broken by impact. Not ranked: supplier_incident (sixth scenario in the portal; judged lower than the five above).

## Each risk: confidence and reversal hypothesis

### 1. warehouse_ransomware (provisional)
- **Basis:** one event could stop warehouse fulfilment during peak, so impact feels maximal. D03 says recovery is tested quarterly.
- **Confidence: low.** Impact is judged from the scenario name; I have no event count or loss figure.
- **Reversal hypothesis:** if the 24-month data shows few or no realized ransomware events, its expected annual loss in euros could fall below more frequent, moderate risks, and it would drop from rank 1.

### 2. payment_outage (provisional)
- **Basis:** checkout downtime has a direct revenue effect; D03 says payment hardening is only partially deployed.
- **Confidence: medium.** The control gap is documented in D03, but frequency is unknown.
- **Reversal hypothesis:** if realized outages are frequent and per-event losses are high, it could move to rank 1 in euros, above ransomware.

### 3. loyalty_credential_abuse (provisional)
- **Basis:** D03 says anti-automation thresholds were tuned only on the primary storefront, so attempts feel frequent.
- **Confidence: low.** I am inferring frequency from a control statement, not from events.
- **Reversal hypothesis:** if most attempts are blocked, realized losses could be near zero and it would fall in the money ranking. Attempts are not losses.

### 4. gift_card_fraud (provisional)
- **Basis:** a plausible fraud channel during peak gift-card sales.
- **Confidence: medium.** Plausible, but I have no feel for frequency or loss size.
- **Reversal hypothesis:** if realized fraud events are regular, it could move above loyalty abuse and ransomware in euros.

### 5. cloud_replica_exposure (provisional)
- **Basis:** a data exposure would be serious, but I rated likelihood low (2).
- **Confidence: low.** The likelihood bin is a guess with no reference period.
- **Reversal hypothesis:** if realized events are frequent, the low likelihood bin hides the actual count and it could rise near the top in euros.

## Overall confidence

Overall low. The ratings rest on document wording (D01, D03) and general retail knowledge, not on event counts or euro losses. Likelihood has no stated reference period, so "3" does not mean any number of events per year. Ties at score 12 have no financial meaning: 3 x 4 and 4 x 3 can be very different euro amounts.
