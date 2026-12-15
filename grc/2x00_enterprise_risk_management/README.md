# 2x00 Enterprise Risk Management: Oriana Retail Group (P1)

This is an enterprise risk management exercise for the fictional Oriana Retail Group. All data is training data. The reports cite evidence by export reference ID rather than copying records.

## Evidence sources (Service Desk Portal, project state P1)

| Reference | Source | Scope receipt | Rows | Population hash (SHA-256) | Created (UTC) |
|---|---|---|---|---|---|
| EVR-P1-0001 | Network discovery: internal hosts | ranges development, store_or_server | 35 | db6e5def0c7be9905b8a6d855aa912097dd5b5de632aad181ff9a8b08bde7d18 | 2026-12-15T19:16:18Z |
| EVR-P1-0002 | Cloud resource catalogue | accounts ori-innovation-unmanaged, ori-retail-main | 21 | 5e52f72f3c9044abbad85b0cb7034f6e57627b6e6d9703f1b5afaf3d37cdb8ef | 2026-12-15T19:16:44Z |
| EVR-P1-0003 | CMDB asset register | status active, retired, decommissioned | 45 | 781341cf1b8e7845cba81798974d0b2bac72f92a92b64d30f87c32384861f001 | 2026-12-15T19:17:06Z |
| EVR-P1-0004 | Incident history | categories loyalty, network, payment, phishing; 2024-01-01 to 2025-12-31 | 22 | 32e5d3c87361c026e154dd9e72f880aa0bd408c62faa216654f106903a2b1ff4 | 2026-12-15T19:17:26Z |
| RFC-P1-0001 | Change: CMDB reconciliation | registered ORI-NET-018 and ORI-CL-014; decommissioned ORI-CMDB-008 and ORI-CMDB-021; approved by Retail operations director | - | - | 2026-12-15T19:20:37Z (APPLIED) |
| POST-CHANGE EXPORT | CMDB asset register, all statuses, re-exported after RFC-P1-0001 | see the portal receipt | - | - | - |

Artifact pack: `documents/D01`–`D08`, `data/finance_fixed_assets.csv` (36 rows), `mail/CRO_risk_register_request.eml`.

## Files

| File | Task | Content | Evidence behind it |
|---|---|---|---|
| `README.md` | all | This index of files and evidence | All sources above |
| `instinct.md` | 0 | Five dated risk hypotheses with confidence, objective, outcome, a question that would change my mind, and the owner to consult | Task context only (no exports) |
| `1a-network-flag.txt` | 1 | Network population-completeness token issued by Check my lab | EVR-P1-0001 (all internal ranges, including development) |
| `1a-cloud-flag.txt` | 1 | Cloud population-completeness token issued by Check my lab | EVR-P1-0002 (all billed accounts, including unmanaged) |
| `assets.csv` | 2 | 137 rows joining the CMDB (45), network discovery (35), cloud (21) and finance fixed assets (36): state, owner, crown-jewel status, discrepancy and recommended resolution | EVR-P1-0001/0002/0003, RFC-P1-0001, finance_fixed_assets.csv, D07 |
| `2-flag.txt` | 2 | CMDB reconciled-state token issued by Check my lab | RFC-P1-0001 and the post-change CMDB export |
| `criteria.csv` | 3 | Five impact bands (I1–I5) anchored in euros, payment outage time, records exposed, fulfilment stoppage and recovery obligations, plus five likelihood bands (L1–L5) over a 12-month horizon, with measurement period, peak assumption and the CFO's challenge route | EVR-P1-0004 (loss distribution), D02, D04, D05, D08 |
| `register.csv` | 5 | Twelve governed risks: ten inherited statements rewritten (INH-01..10) and two discoveries (DIS-01 ORI-CL-014, DIS-02 ORI-NET-018) | EVR-P1-0001..0004, RFC-P1-0001, D05, D06, D07 |
| `memo-cfo.md` | 7 | Response to the CFO: two ratings (INH-05, INH-07) reproduced step by step, missing evidence, proposed meeting decisions | EVR-P1-0003, EVR-P1-0004, criteria.csv, register.csv |
| `transfer.md` | 8 | The same method applied to a hypothetical regional hospital (no Oriana access) | None (assumptions stated) |
| `audit.txt` | 9 | Twelve interview answers, each with a claim, a reference and a limitation | All files above |

## Key findings

- **Two live assets were missing from the CMDB:**
  - ORI-NET-018, a payment_test host on the development range;
  - ORI-CL-014, a loyalty database_replica in the unmanaged account ori-innovation-unmanaged.
- **Two assets were recorded retired but still answering:** ORI-CMDB-008 and ORI-CMDB-021. Both were decommissioned through RFC-P1-0001, an operational action authorised by D05.
- **Some records were not reconciled because the sources share no key.** Network host IDs, cloud resource IDs and finance asset IDs have no field in common with CMDB IDs. They are listed in `assets.csv` for owner attestation rather than force-matched.
- **The crown-jewel flags in the CMDB do not match D07.** Payment authorisation and fulfilment were nominated as crown jewels, but no payment or warehouse CI is flagged.
- **The owner recorded for ORI-NET-018 is disputed.** It was registered as Warehouse IT, but every payment CI in the CMDB is owned by Store operations. This is open for owner attestation.

## Limitations

- The D05 numeric threshold annex was not supplied.
- No peak/off-peak revenue data was supplied.
- The incident history has no events after 2025-09-30.
