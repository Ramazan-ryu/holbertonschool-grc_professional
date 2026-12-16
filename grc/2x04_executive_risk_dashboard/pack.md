# Risk Committee Decision Pack: Loyalty Credential Stuffing

**Oriana Retail Group** | Prepared by the cyber risk analyst for the CRO | Six weeks after the P4 treatment decision
**Evidence base:** EVR-P5-0001 to EVR-P5-0005, RUN-P5-FCEB9199, RFC-P5-0001 to RFC-P5-0007, artifact pack D01-D04, P1 `../2x00_enterprise_risk_management/register.csv` (INH-04), P3 `../2x02_risk_assessment_report/ranges.csv` and `report.md`.

---

## 1. Summary for the committee

1. **Event outcome:** a credential-stuffing attack on loyalty sign-in made 28,000 attempts; 429 customer accounts were compromised; detection took 32 minutes (RUN-P5-FCEB9199).
2. **Treatment in place:** the funded P4 set T01 + T03 + T10 (EUR 315,000) was in place and did not prevent compromise.
3. **Risk rating:** P1 risk INH-04 moves from residual I4xL3=12 High to I4xL4=16 Critical, above tolerance.
4. **Monitoring:** the inherited KRI counted raw failed logins with no denominator and did not match incident months. A seasonal rate KRI is now **operational**, not just requested (Section 7).
5. **Decisions requested:** four named decisions in Section 8.

## 2. Event outcome

| Item | Value | Source |
|---|---|---|
| Run | RUN-P5-FCEB9199 | EVR-P5-0005, created 2026-12-16T05:15:39Z |
| Attack type | credential_stuffing (fixed scenario) | EVR-P5-0005 |
| Attempts | 28,000 | EVR-P5-0005 |
| Compromised loyalty accounts | 429 (429 / 28,000 = 1.53% of attempts) | EVR-P5-0005 |
| Detection delay | 32 minutes | EVR-P5-0005 |
| Alert active at time of run | KRI-OLD-01 only (raw failed count, threshold 5,000) | EVR-P5-0003 |

The scenario (type, target, volume) is fixed; the number compromised and the detection delay depend on the P4 treatment replayed.

## 3. P4 inputs and fallback

| Item | Value |
|---|---|
| Runtime input | Approved P4 fallback, portal-validated (a student-authored plan.md is not a signed input) |
| Funded controls | T01 + T03 + T10 |
| Funded cost | EUR 315,000 |
| Signed input hash | `fceb919958285b0ce1ee340222e12dae67a2f7cf363900ca666a3fa7482ef75b` |
| Deferred controls | All other P4 options; assumed not operating |
| Control state before P4 | Partial, 52% coverage, anti-automation on primary storefront only (EVR-P3-0012) |
| Effectiveness after P4 | Measured for the funded set as a whole: 429 compromises, 32 min detection. No per-control execution evidence exists |

## 4. 12-month KRI rate and data provenance

KRI = failed / (failed + successful) x 100, loyalty sign-ins, all client populations.
**Provenance:** EVR-P5-0001, daily export, both outcomes, 2027-01-01 to 2027-12-28, 336 days (the export holds 28 days per month); scope receipt confirms both outcomes, daily granularity and full window. Monthly totals cross-checked against EVR-P5-0002. The artifact file `candidate_kri_history.csv` is **not** used: its volumes are about 8 times the portal's and two of its month labels (second January to February, second May to December) are provisional and unverified.

| Month | Failed (numerator) | Failed + successful (denominator) | Rate % |
|---|---|---|---|
| 2027-01 | 310 | 25,869 | 1.198 |
| 2027-02 | 310 | 25,913 | 1.196 |
| 2027-03 | 310 | 25,827 | 1.200 |
| 2027-04 | 313 | 26,313 | 1.190 |
| 2027-05 | 307 | 25,649 | 1.197 |
| 2027-06 | 314 | 26,324 | 1.193 |
| 2027-07 | 309 | 26,120 | 1.183 |
| 2027-08 | 313 | 26,244 | 1.193 |
| 2027-09 | 307 | 25,869 | 1.187 |
| 2027-10 | 1,271 | 50,815 | 2.501 |
| 2027-11 | 1,253 | 50,138 | 2.499 |
| 2027-12 | 1,259 | 50,423 | 2.497 |

### Seasonal rates

| Season | Dates | Days | Failed | Failed + successful | Rate % | Daily range % |
|---|---|---|---|---|---|---|
| Off-peak | 2027-01-01 to 2027-09-28 | 252 | 2,793 | 234,128 | 1.193 | 1.143 to 1.253 |
| Peak | 2027-10-01 to 2027-12-28 | 84 | 3,783 | 151,376 | 2.499 | 2.472 to 2.526 |

Traffic roughly doubles at peak and the failure rate roughly doubles with it, so one fixed threshold either alerts on every normal peak day or misses off-peak attacks. A fixed 2.0% threshold would have fired on all 84 normal peak days.

## 5. Tolerance breaches (with denominators)

| Measure | Value and denominator | Limit | Breach? |
|---|---|---|---|
| Account compromise in the attack | 429 compromised / 28,000 attempts = 1.53% | P1 INH-04 residual accepted at I4xL3=12 High | **Yes**: one successful attack restores L4, giving I4xL4=16 Critical; P1 D05 requires CFO escalation and a risk committee appetite exception |
| Off-peak failed-sign-in rate | 2,793 / 234,128 = 1.193%; daily max 1.253% | 1.5% (RFC-P5-0007) | No |
| Peak failed-sign-in rate | 3,783 / 151,376 = 2.499%; daily max 2.526% | Peak threshold approved in RFC-P5-0007 | Normal peak days are within the verified seasonal design |
| Euro appetite | Loss per compromised account not evidenced | P3: EUR 2.5m P90 annual loss | **Cannot be tested** until Finance costs an account |

The daily export has no rows flagged as generated attack, so the attack is evidenced by the run, not by a breach in the daily rate.

## 6. Residual risks

| Risk | Before attack | After attack | Owner |
|---|---|---|---|
| INH-04 loyalty credential abuse | I4xL3=12 High (P1); P3 EUR 0-171,772 per year, P90 0.09m, below appetite | I4xL4=16 Critical, above tolerance; EUR range not re-computed | Loyalty team; CFO above threshold |
| Monitoring blind spot | Raw-count KRI-OLD-01 with 5 unexplained breaches (Jan, Apr x2, Jul, Oct), none in an account_abuse month (Mar, Aug, Nov, Dec provisional) | Reduced: seasonal rate alert operational (RFC-P5-0007); KRI-OLD-01 still active until retired | CRO |
| Historic account abuse | INC-E-003, INC-E-009, INC-E-012, INC-E-006 (provisional label) | Unchanged; causal link to the run not established | Loyalty team |

## 7. Alert status: operational vs. requested

| Change | Status | What proves it |
|---|---|---|
| RFC-P5-0001, 0002, 0005, 0006 | Approved and applied, **not effective**: post-check showed the peak event did not trigger | Workflow histories |
| RFC-P5-0003, 0004 | **Rejected**: no documented rollback plan | Workflow histories |
| RFC-P5-0007 | **Operational**: approved by Chief risk officer, executed and applied 2026-12-16T05:39:03Z; post-implementation check passed (representative peak event triggers; off-peak threshold above normal variation) | Workflow history and post-implementation results |

An approval form alone does not make an alert live; only RFC-P5-0007 meets approved + executed + verified trigger. The alert was applied after the attack run, so it did not shorten the 32-minute detection.

## 8. Decisions requested

| # | Decision | Owner | Deadline (proposed) | Evidence |
|---|---|---|---|---|
| 1 | **Approve** a second factor or step-up on all loyalty sign-ins and client populations, plus anti-automation beyond the primary storefront, **or grant** a formal appetite exception for INH-04 at Critical | Loyalty team (asset owner) to propose; CFO for financial acceptance; risk committee for the exception | Owner proposal by 2027-01-15 (P1 INH-04 review date) | RUN-P5-FCEB9199; EVR-P3-0012 |
| 2 | **Retire** KRI-OLD-01 and **adopt** the seasonal rate KRI as the committee KRI | CRO; SIEM administrator executes | Change raised within 2 weeks of this meeting | RFC-P5-0007; EVR-P5-0003/0004 |
| 3 | **Direct** Finance to cost one compromised loyalty account so euro exposure can be compared with the P3 appetite | CFO | 2027-01-15 | P3 report limitations |
| 4 | **Require** SME sign-off on the two provisional month labels before calendar-month conclusions are reported | Enterprise Risk Office | 2027-01-31 | Artifact README |

## 9. Limitations (disclose before the decision)

1. The attack outcome is a deterministic simulation; it is kept separate from observed sign-in rates, approved thresholds and accepted residual risk.
2. The runtime input was the approved P4 fallback; individual control effectiveness for T01, T03 and T10 is unverified.
3. RUN-P5-FCEB9199 was recorded before a lab reset; a post-reset re-run should show the same signed input hash before it is relied on as current.
4. The daily export holds 28 days per month and no attack-flagged rows.
5. EUR loss per compromised account is not evidenced; the P3 range is not re-computed.
6. The INC-E account_abuse records are not causally linked to the run.

## 10. Next reporting and check dates

| Check | Owner | Frequency / date |
|---|---|---|
| Seasonal KRI rate (off-peak and peak) with numerator and denominator | CRO | Monthly to the risk committee; next report 2027-01-31 |
| Alert still live: re-run post-implementation check after any SIEM change or lab reset | SIEM administrator | After each change; next check before 2027-01-31 |
| INH-04 re-rating after Decision 1 | Loyalty team | 2027-01-15 |
| Post-reset attack re-run to confirm signed input hash | Cyber risk analyst | Before the next committee meeting |

## 11. Prior heat map vs. evidence

| Prior heat map said (D02) | Evidence shows |
|---|---|
| Credential abuse "red" on raw failed counts, higher at peak | Peak rate is higher but so is legitimate traffic; the rate with its denominator is the comparable signal |
| Old alert breaches mean attacks | Breach months and account_abuse months do not overlap |
| Funded controls mean the risk is treated | 429 accounts still compromised; INH-04 is Critical until Decision 1 |
