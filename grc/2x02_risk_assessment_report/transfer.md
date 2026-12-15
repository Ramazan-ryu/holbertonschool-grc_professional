# Transfer: another sector (Task 8)

## Organisation

A regional logistics firm (fictional; no Oriana identifiers or data reused) running a warehouse management system, a fleet telematics platform, a customer booking portal and an EDI link with retail clients. It has four colour-coded cyber risks on a 5 x 5 matrix.

## Business objectives

1. Deliver on time during the client's peak season (contract service levels).
2. Keep the booking portal and EDI available to clients.
3. Avoid contractual penalties and loss of key accounts.
4. Protect customer and driver personal data.

## The four colour-coded risks

| Risk | Matrix colour |
|---|---|
| Ransomware on the warehouse management system | red |
| Telematics outage (fleet cannot be dispatched) | amber |
| Booking portal credential abuse | amber |
| EDI partner compromise | yellow |

## How loss ranges could reverse the ranking

- Ransomware is red because of impact, but if it is rare (for example 0-1 events in 24 months) its expected annual loss can sit below a frequent, moderate risk.
- Telematics outages may be frequent but short. Measured as events per year x hours down x penalty per late delivery, it could become the largest annual loss despite an amber cell.
- EDI compromise is yellow, but one event could trigger contractual credits across several clients. A wide high tail could move it up on P90 even if its mean stays low.

## Working assumptions

- Frequency comes from realized events only; blocked attempts are reported separately.
- Losses include penalties, lost margin, recovery labour and client credits, in EUR per event.
- One risk is modelled at a time; correlation between risks is ignored and disclosed.

## Defensible scenario and measurement choices

1. **Population:** request 24 months of security events covering all four risks and both dispositions (blocked and realized), then join realized events to service-desk incidents by ID. Check the receipt's date window and row count before use.
2. **Loss magnitude:** build per-event loss intervals from the firm's own finance records (penalty invoices, overtime, client credits), mapped to each risk. Industry figures are context, not point estimates.
3. **Calibration:** have estimators give 90 percent intervals on questions whose answers can later be verified (for example last quarter's outage hours). Track how many intervals contain the true value; below about 90 percent indicates overconfidence. Until outcomes exist, label estimates as unvalidated judgement.
4. **Appetite reporting:** model P50/P90 per risk with stated bounds, iterations and seed, compare the P90 to the board's annual-loss appetite, and report a breach as provisional until inputs are verified.

## Two facts to request before finalising a decision

1. The firm's 24-month incident log with dispositions and incident IDs, scoped to the four risks.
2. The contractual penalty schedule with its largest clients (rate per late delivery or hour of EDI downtime).

## Reporting uncertain exposure without private logs

Until the firm's own logs arrive, I would present each risk as a range with its assumptions, label every figure as provisional, show which assumption moves P90 the most, and state what new evidence would change the ranking. No invented incident counts or IDs are used.
