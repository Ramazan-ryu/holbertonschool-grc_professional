# First instinct: five risks (dated hypothesis)

**Date:** 2026-12-15
**Author:** CRO, Oriana Retail Group
**Basis:** task context only. The register has one cyber line, "Cyber attack: High". The network, CMDB and finance inventories disagree. The CFO doubts that abstract impact grades are useful.
**Status:** hypothesis. I will not edit it after discovery; results are compared in `register.csv` and `audit.txt`.

> Integrity note: I recorded this on the same day the portal evidence was collected. It is limited to what the task context states, and no asset IDs, figures or findings from the exports have been added.

| # | Risk hypothesis | Business objective | Threatened outcome | Confidence | Question that would change my mind | Decision owner to consult |
|---|---|---|---|---|---|---|
| 1 | Assets that are live but missing from the CMDB (shadow IT) are unpatched and unmonitored | Keep store and online trading available and secure | Breach or outage starts on an asset nobody owns or watches | High (70%) | Does an all-range, all-account discovery match the CMDB one for one? | Asset owners; Retail operations director |
| 2 | Card payments stop in stores or online during peak trading | Take payment on every sale, especially in peak season | Lost sales and customer abandonment for each hour of outage | Medium (50%) | Is there tested failover, and how many minutes of outage happened last peak? | Retail operations director |
| 3 | Customer or loyalty data is exposed by external attack or a forgotten data copy | Keep customer trust and meet data-protection obligations | Regulator notification, fines and loss of loyalty members | Medium (50%) | Where are all copies of customer data held, and are they all under managed access control? | Data owner (loyalty/customer); CFO for financial exposure |
| 4 | Phishing or credential theft gives access to back-office functions (e.g. refunds, gift cards) | Prevent fraud losses and protect cash-equivalent products | Direct financial loss through fraudulent transactions | Medium (40%) | Do incident records show phishing turning into financial loss, and is MFA enforced? | Retail operations director; CFO above threshold |
| 5 | Ransomware or destructive malware stops warehouse fulfilment | Deliver online orders on time | Multi-day fulfilment stoppage and recovery cost | Low-medium (30%) | Have backups been restored in a test within the last 12 months? | Retail operations director; Risk committee for appetite |

## Why "Cyber attack: High" is not usable

It names no asset, event, consequence, owner or evidence. The CFO cannot test or reproduce it, and it cannot be assigned to anyone who has authority to accept or treat it.

## What I expect discovery to show

- More assets live than recorded, especially in development and non-main cloud accounts.
- Finance asset records that cannot be tied to technical identifiers.
- Some records marked retired whose systems are still running.
