# 2x02 Risk Assessment Report: Money, Not Colors

Quantified cyber risk assessment for the fictional Oriana Retail Group (P3).

| File | Task | Content | Evidence source |
|---|---|---|---|
| `instinct.md` | 0 | Five risks rated on a 5 x 5 matrix before seeing event data, with confidence and possible reversals | D01 (method only), D03 |
| `1a-flag.txt` | 1 | Lab token for population-complete SIEM evidence | EVR-P3-0008 (240 rows, 2025-01-01 to 2026-12-31) |
| `calibration.csv` | 2 | 20 subjective estimates with evidence ID, confidence and limitations | Workbook `Estimates` sheet; EVR-P3-0008, EVR-P3-0012, D03-D06 |
| `ranges.csv` | 3 | Frequency, per-event loss and annual loss intervals per scenario | EVR-P3-0008; `data/internal_loss_history.csv` |
| `3-flag.txt` | 3 | Not submitted: the lab validator did not issue a token (payment_outage loss interval rejected) | Check my lab |
| `contrast.md` | 5 | Matrix ranks vs modelled P50/P90, sensitivity, appetite status | Workbook `Distribution` (1000 iterations, seed 27183); D02 |
| `report.md` | 7 | Decision-ready (provisional) five-scenario assessment for the CFO | All of the above; D05 critiqued, not used as a source |
| `transfer.md` | 8 | Same method applied to a fictional logistics firm | No Oriana data |
| `audit.txt` | 9 | Answers to the 12 auditor prompts with references and limitations | Files in this directory |

Evidence IDs: EVR-P3-0001 (12-month default, rejected as incomplete), EVR-P3-0003 / EVR-P3-0012 (control state), EVR-P3-0005 (blocked only), EVR-P3-0008 (full population, used).

Prerequisites P1 `register.csv` and P2 `impact.csv` were not available for this run and were not reused.
