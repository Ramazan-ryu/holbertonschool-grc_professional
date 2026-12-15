# Risk Committee Decision Pack: Loyalty Credential Stuffing

**Oriana Retail Group** | Prepared by: Cyber Risk Analyst for the CRO | Six weeks after the P4 treatment decision
**Evidence base:** EVR-P5-0001 to EVR-P5-0004 (post-reset), RUN-P5-FCEB9199 / EVR-P5-0005, RFC-P5-0007, artifact pack D01 to D04.

---

## 1. Summary for the committee

1. A credential-stuffing attack against the loyalty site compromised **429 customer accounts** from **28,000 attempts** (1.53% per attempt), with a **32-minute** detection delay, under the funded P4 plan T01 + T03 + T10 (EUR 315,000).
2. The inherited heat map and KRI did not measure this risk. The old KRI counted raw failed logins with no denominator; it recorded 5 "breaches" in months with no account-abuse incident and missed all 4 incident months.
3. A **seasonal rate KRI** is now live and verified (RFC-P5-0007, CRO-approved, post-check passed).
4. **Decisions requested:** see Section 6.

## 2. 12-month KRI trend (failed / (failed + successful) x 100)

Source: EVR-P5-0001, daily, both outcomes, 2027-01-01 to 2027-12-28 (336 days, 28 per month). Validated by Check my lab.

| Month | Failed | Total sign-ins | Rate % |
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

## 3. Seasonal rates

| Season | Days | Failed | Total | Rate % | Daily range % |
|---|---|---|---|---|---|
| Off-peak (Jan to Sep) | 252 | 2,793 | 234,128 | 1.193 | 1.143 to 1.253 |
| Peak (Oct to Dec) | 84 | 3,783 | 151,376 | 2.499 | 2.472 to 2.526 |

Traffic roughly doubles at peak and the failure rate roughly doubles with it. A single fixed threshold either alerts on every normal peak day or misses off-peak attacks.

## 4. Exceptions and evidence conflicts

| Item | Finding | Reliability |
|---|---|---|
| Old KRI-OLD-01 | Raw failed count, threshold 5,000; monthly failed count never exceeded 1,271, yet the trail (EVR-P5-0004) shows 5 breaches (Jan, Apr x2, Jul, Oct) | Alert trail not supported by the population data |
| Duplicate alert events | KRI-E-013 to KRI-E-016 duplicate Feb to May | Data-quality defect |
| Candidate KRI history CSV | Volumes about 8x portal volumes; rates 1.8% to 4.1%; Dec labelled off-peak; two month labels provisional | Not authoritative; portal export preferred |
| Prior heat map (D02) | Three red cells; no numerator, denominator, dates or action status | Not decision-grade |
| Attack rows | Daily export has no rows flagged as generated attack | Disclosed limitation |

## 5. Scenario-linked losses

| Scenario | Evidence | Observed | Loss in EUR |
|---|---|---|---|
| Credential stuffing, loyalty accounts | RUN-P5-FCEB9199 | 429 accounts compromised; 32 min detection | Not evidenced. Finance to value points theft, fraud handling and customer contact per account |
| Historic account abuse | INC-E-003, INC-E-009, INC-E-012, INC-E-006 (provisional) | 3 to 4 incidents in 12 months | Not evidenced |

## 6. Decisions requested

| # | Exposure above tolerance | Decision requested | Owner | Evidence |
|---|---|---|---|---|
| 1 | 429 accounts compromised despite funded P4 plan | **Approve** extending a second authentication factor (or step-up) to all loyalty sign-ins and all client populations, or **formally accept** the residual risk with a named acceptor | CRO to recommend; Head of E-commerce / Loyalty to own | RUN-P5-FCEB9199 |
| 2 | Monitoring blind spot | **Retire** KRI-OLD-01 and **adopt** the seasonal rate KRI as the committee KRI | CRO | RFC-P5-0007, EVR-P5-0003/0004 |
| 3 | Unquantified loss | **Direct** Finance to cost one compromised account so the next pack shows EUR exposure | CFO | - |
| 4 | Data quality | **Require** SME sign-off on the two provisional month labels before calendar conclusions are reported | Enterprise Risk Office | Artifact README |

## 7. Prior heat map vs. evidence

| Prior heat map said | Evidence shows |
|---|---|
| Credential abuse "red" on raw failed counts, higher at peak | Peak rate is higher, but so is legitimate traffic; the rate, not the count, is the comparable signal |
| Old alert breaches = attacks | Breach months and incident months do not overlap |
| Funded controls = risk treated | 429 accounts still compromised; residual risk remains above tolerance until Decision 1 |
