# First instinct: six potential obligation sources

**Status of this file:** every entry below is a **hypothesis, not a legal conclusion**. It was written before the artifact pack documents were opened, using the project brief as the starting point. It is kept unchanged so that later files can show where evidence altered the starting position.

| ID | Potential source (hypothesis) | Expected owner | Likely conflict | Verification question (what would confirm or refute it) |
|---|---|---|---|---|
| H1 | **NIS2** (Directive (EU) 2022/2555): management, risk-management and incident-reporting duties may apply to Harborline directly as a managed service provider | CEO / management body, supported by the ISMS manager | Management may treat NIS2 as an IT task, or as something only clients must meet; its staged reporting clock may be confused with a contract clock | Do Harborline's sector, size and place of establishment put it in scope, and which national law transposes Arts 20, 21 and 23? Refuted if it falls below the size threshold and no exception applies |
| H2 | **GDPR Art 28 and the data processing agreement**: Harborline probably acts as processor when it can reach client personal data through remote tooling | Data protection lead / legal | "We only manage servers" versus actual technical ability to access personal data; processor notice to the controller confused with the controller's own notice to the authority | Does a signed DPA name Harborline as processor for these services, and what notice trigger does it use? Refuted if Harborline has no access to personal data |
| H3 | **Client contract security annexes**: each client may have negotiated its own incident notice, audit right and control requirements | Service Delivery, with account management | Sales may assume that all clients have the same terms, or that a certificate satisfies them; a 24-hour notice may be treated as the NIS2 24-hour warning | For each client, what exact words define the trigger, recipient, clock start and audit right? Refuted if the annexes are unsigned or contain no such terms |
| H4 | **ISO/IEC 27001 certification expectation**: clients may require certification by a date, which would turn a voluntary standard into a commercial commitment | ISMS manager, with CEO as sponsor | The CEO may prefer the narrowest scope while clients assume that the certificate covers the service they buy | Is certification a signed obligation or only a questionnaire answer, and what scope and date does it state? Refuted if no signed document requires it |
| H5 | **Remote-management (RMM) privileged access commitments**: MFA and access control promised to clients may not hold for accounts that live only inside the RMM tool | Service Delivery / RMM platform owner | The identity provider can report full MFA coverage while tool-local administrators are outside its population | Does every enabled RMM administrator, federated and local, appear in the identity provider with MFA enforced? Refuted if the full-population export shows no unmatched or unenforced account |
| H6 | **Backup, restore-test and patch service levels**: operational promises may be stricter than what client-level records show | Service Delivery / operations | A portfolio average or a "success" job status may hide failed jobs, missing restore tests or low patching for one client | Per client and system, what is the last job status, last restore test and patch percentage compared with the signed target? Refuted if every system meets its own clause |

## What I would expect to be wrong about

- I may be overestimating how much is *legal* duty and underestimating how much is *contract* duty.
- I am assuming that two "24-hour" clocks exist and are different. If the annex wording adopts the statutory trigger, that assumption fails.
- I am assuming that the clients' terms differ from one another. Identical annexes would remove one conflict from H3.
- A CSF profile is not listed as an obligation source because I expect it to be a voluntary outcome framework. A contract that mandates it would change that.

## How these hypotheses will be tested

1. Read the signed annexes and the DPA for trigger, recipient and clock.
2. Compare the RMM population (all clients, all identity kinds) with the identity-provider population.
3. Read client-level backup, restore-test and patch rows, not averages.
4. Record confirmed duties in `obligations.csv` and observed shortfalls in `gaps.csv`. Nothing in this file should be cited as evidence.
