# Answers to the Risk Committee Chair

## 1. Why does the numerator alone mislead?

Failed logins rise whenever traffic rises. At peak (Oct to Dec) total sign-ins roughly double, from about 26,000 to about 50,000 a month, and failed logins rise from about 310 to about 1,260. Comparing raw counts makes every peak month look like an attack. The rate `failed / (failed + successful) x 100` shows a stable 1.19% off-peak and 2.50% at peak (EVR-P5-0001). The inherited KRI-OLD-01 used the raw count with denominator "1", and its trail (EVR-P5-0004) records 5 breaches in months with no account-abuse incident while missing all 4 incident months.

## 2. How did P4 change the outcome?

The replay used the approved P4 fallback, T01 + T03 + T10 (EUR 315,000), signed input hash `fceb9199...`. Of 28,000 attempts, 429 accounts were compromised (1.53%), detected after 32 minutes (RUN-P5-FCEB9199). The funded set did not prevent compromise. Without a no-treatment baseline run we cannot quantify how much worse the outcome would have been. We do not claim any individual control operated: there is no execution evidence per control.

## 3. False positives from fixed thresholds

A fixed 2.0% threshold (the prior threshold in the candidate history) would never fire off-peak and would fire on **all 84** normal peak days. A fixed threshold set above the peak range would miss any off-peak attack raising the rate from 1.2% to just under 2.5%. Hence the seasonal rule: off-peak 1.5% (above the off-peak maximum of 1.253%) and peak TODO% (RFC-P5-0007).

## 4. Were limits breached?

- **KRI:** the observed population rates stay within normal seasonal ranges; the daily export contains no rows flagged as attack days, so the attack itself is evidenced by the simulation run, not by the daily rate.
- **Tolerance:** yes. 429 compromised customer accounts in one attack is above the committee's tolerance for customer account compromise. TODO: cite the tolerance figure from P1/P3; D01 gives no numeric tolerance.

## 5. What should be authorised next?

1. Second authentication factor or step-up on all loyalty sign-ins and client populations (or formal acceptance by the accountable executive).
2. Retire KRI-OLD-01; adopt the seasonal rate KRI (live, RFC-P5-0007).
3. Finance costing of one compromised account.
4. SME sign-off on the two provisional month labels.

## 6. Who owns the actions?

| Action | Owner | Authority |
|---|---|---|
| Seasonal KRI alert | CRO | Approved RFC-P5-0007 (D04: CRO approval required; CISO approval not valid) |
| Authentication control decision / risk acceptance | Head of E-commerce / Loyalty (risk owner) | Committee decision; CRO recommends |
| SIEM rule operation and rollback | SIEM administrator | Rollback plan in RFC-P5-0007 |
| Loss valuation | CFO | Committee direction |
| Data reconciliation | Enterprise Risk Office | SME sign-off |
