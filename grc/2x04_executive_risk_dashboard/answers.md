# Answers to the Risk Committee Chair

Evidence receipts used: EVR-P5-0001 (daily loyalty sign-ins, failed + successful, 2027-01-01 to 2027-12-28, 336 days), EVR-P5-0002 (monthly cross-check), EVR-P5-0003 (SIEM KRI definitions), EVR-P5-0004 (SIEM alert trail), EVR-P5-0005 / RUN-P5-FCEB9199 (attack run, signed input sha256 `fceb9199...ef75b`, export hash `69ec4183...c7d7`), RFC-P5-0001 to RFC-P5-0007 (alert changes), P1 `register.csv` INH-04, P3 `ranges.csv` and `report.md`, artifact D01-D04.

## 1. Why does the numerator alone mislead?

- **Numerator** = failed loyalty sign-ins. **Denominator** = failed + successful loyalty sign-ins over the same days and population. KRI = numerator / denominator x 100.
- At peak, total sign-ins roughly double (about 26,000 to about 50,000 a month) and failures rise from about 310 to about 1,260 (EVR-P5-0001). A raw count makes every peak month look like an attack.
- With the denominator the picture is stable: off-peak 2,793 / 234,128 = 1.193%; peak 3,783 / 151,376 = 2.499%.
- The inherited KRI-OLD-01 uses raw failed count with denominator "1" and a 5,000 threshold (EVR-P5-0003). Its trail shows 5 breaches in Jan, Apr (x2), Jul and Oct (EVR-P5-0004), yet no month exceeded 1,271 failures, and none of those months matches an account_abuse record (Mar, Aug, Nov, Dec provisional). The count-based alert is not decision-useful.

## 2. How did P4 change the outcome? (P4 dependency)

- The scenario is fixed (credential stuffing, loyalty sign-in, 28,000 attempts). What depends on P4 is how many attempts succeed and how fast detection happens.
- Replayed input: approved P4 fallback, funded T01 + T03 + T10, EUR 315,000, signed input `fceb9199...ef75b` (EVR-P5-0005). Deferred P4 options are assumed not to operate.
- Outcome: 429 accounts compromised (429 / 28,000 = 1.53% of attempts), detected after 32 minutes (RUN-P5-FCEB9199).
- Limit of the claim: no no-treatment run exists and there is no per-control execution evidence, so I do not attribute the result to any single control, and I cannot say how many accounts P4 saved.

## 3. False alarms from fixed thresholds (seasonality)

- Daily off-peak rates run 1.143% to 1.253%; daily peak rates run 2.472% to 2.526% (EVR-P5-0001).
- A fixed 2.0% threshold (the prior threshold in `candidate_kri_history.csv`) would never fire off-peak and would fire on **all 84** normal peak days: 84 false alarms.
- A fixed threshold above 2.526% would stop the false alarms but would miss an off-peak attack that lifted the rate from 1.2% to just under 2.5%.
- Hence a seasonal design: off-peak threshold 1.5% (above the off-peak daily maximum) and a separate peak threshold (RFC-P5-0007).
- The candidate CSV's two provisional month labels are not used for any calendar conclusion.

## 4. Appetite vs. tolerance: were limits breached?

- **Appetite** is the overall amount of risk the board is willing to take. P3 states it in euros: EUR 2.5m P90 annual loss. Loyalty credential abuse sat below it (P90 EUR 0.09m).
- **Tolerance** is the acceptable deviation for a specific risk or measure. Here: P1 INH-04 accepted at residual I4xL3=12 High, and the KRI thresholds (off-peak 1.5%, seasonal peak threshold).
- **Tolerance breached:** yes. One successful attack (429 / 28,000) restores INH-04 to L4, giving I4xL4=16 Critical, above the P1 residual. Under P1 D05 this needs CFO escalation and a risk committee appetite exception.
- **Appetite:** cannot be tested yet. The loss per compromised account is not evidenced, so the P3 euro range has not been re-computed.
- **KRI thresholds:** the observed daily rates stay inside their normal seasonal ranges. The daily export has no attack-flagged rows, so the attack is evidenced by the run, not by a KRI breach.

## 5. What should be authorised next? (response priority)

| Priority | Requested decision | Decision maker | Status |
|---|---|---|---|
| 1 | Second factor or step-up on all loyalty sign-ins and client populations, plus anti-automation beyond the primary storefront, or a formal appetite exception for INH-04 at Critical | Risk committee, on proposal from the Loyalty team; CFO for financial acceptance | **Requested**, not yet decided |
| 2 | Retire KRI-OLD-01 and adopt the seasonal rate KRI as the committee KRI | CRO | **Requested**; seasonal rule already in place, KRI-OLD-01 still active |
| 3 | Finance to cost one compromised account | CFO | **Requested** |
| 4 | SME sign-off of the two provisional month labels | Enterprise Risk Office | **Requested** |

Priority 1 comes first because it is the only one that reduces customer compromise; the others improve measurement.

## 6. Who owns the actions, and how is it escalated?

| Action | Owner | Authority / escalation |
|---|---|---|
| Treatment or acceptance of INH-04 | Loyalty team (asset owner, P1) | Above threshold: CFO; appetite exception: risk committee (P1 D05) |
| Seasonal KRI alert | CRO | D04: SIEM seasonal alert needs CRO approval; a CISO approval would not make it live |
| SIEM rule operation and rollback | SIEM administrator | Rollback plan in RFC-P5-0007; report rollback to CRO within 24 hours |
| Loss valuation | CFO | Report to the committee |
| Data reconciliation | Enterprise Risk Office | SME sign-off |

## 7. Alert status: what is evidenced and what is not

- RFC-P5-0007: approved by Chief risk officer, executed and applied 2026-12-16T05:39:03Z; post-implementation check reports that the representative peak event triggers and the off-peak threshold sits above normal variation. That is the evidence of operational state, not the request form.
- Earlier RFCs (0001, 0002, 0005, 0006) were approved and applied but failed the post-check; RFC-P5-0003 and 0004 were rejected for missing a rollback plan. Approval alone did not make an alert work.
- The alert was applied after the attack run, so it did not affect the 32-minute detection.
- Verification is against the simulated daily history only; it must be re-checked after any SIEM change or lab reset.

## 8. Limitations

1. The attack outcome is a simulation, recorded before a lab reset; a re-run should reproduce the same signed input hash.
2. Individual effectiveness of T01, T03 and T10 is unverified.
3. EUR loss per compromised account is not evidenced.
4. The daily export holds 28 days per month and no attack-flagged rows.
5. The INC-E account_abuse records are not causally linked to the run.
