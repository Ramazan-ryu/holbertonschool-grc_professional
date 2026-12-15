# Transfer: applying the method to a regional hospital

**Date:** 2026-12-15
**Scope:** a hypothetical regional hospital that inherited five one-word risk statements: ransomware, cloud, medical devices, phishing and suppliers. I have no access to its systems. Every asset named below is an asset class to discover, not a known ID.

## 1. Business objectives

1. Deliver safe, timely patient care (emergency, theatres, inpatient wards).
2. Protect patient health records and meet data-protection obligations.
3. Keep clinical systems available: electronic patient record (EPR), laboratory, imaging (PACS) and pharmacy.
4. Stay within budget and meet regulator and commissioner reporting duties.

## 2. Working assumptions (to be verified)

- About 400 beds, an emergency department and theatres; the EPR is the central clinical system.
- Some services are hosted with cloud or managed providers; billing accounts may exist outside IT's tenant, as they did at Oriana.
- A medical-device inventory exists, but like a CMDB it probably misses some networked devices.
- A cyber incident that forces downtime triggers paper procedures and ambulance diversion.

## 3. Five inherited statements rewritten as cause–event–asset–impact risks

| # | Inherited | Cause | Event | Asset (class) | Impact (measurable) | Evidence to request | Business owner |
|---|---|---|---|---|---|---|---|
| H1 | Ransomware | Criminal group gets in through remote access | Encryption of EPR and clinical file servers | EPR servers and backups | Hours on downtime procedures; patients diverted per day; elective procedures cancelled | Full network discovery including clinical VLANs; last EPR restore-test record | Chief operating officer |
| H2 | Cloud | Misconfigured storage in an unmanaged billing account | Patient data publicly exposed | Cloud storage holding imaging or research copies | Number of patient records exposed; notifications to regulator and patients | Cloud billing export covering **every** account billed to the hospital | Data protection officer / Caldicott guardian |
| H3 | Medical devices | Unpatched networked device on a flat network | Infusion pumps or imaging devices unavailable or manipulated | Networked medical devices | Devices out of service × hours; procedures delayed | Device inventory reconciled with network discovery; vendor patch status | Medical director |
| H4 | Phishing | Clinician credentials stolen | Unauthorised access to patient records or payroll fraud | Email and identity platform; EPR accounts | Records accessed without authorisation; euros of fraudulent payments | Incident history (24 months) by category; MFA coverage report | Chief information officer |
| H5 | Suppliers | Pathology or EPR supplier outage or breach | Loss of lab results or the EPR service | Supplier-hosted lab system | Turnaround time for test results (hours); patients with delayed results | Supplier SLAs, exit plans and incident notifications | Chief operating officer; Finance director for contract exposure |

## 4. Defensible scenario and measurement choices

1. **Measure clinical impact in operational units before euros.** At a hospital the primary loss is patient harm and delay: diversions, cancelled procedures, result turnaround. Euros come second, from cancelled-activity tariffs and recovery cost. The equivalent of Oriana's "peak" is a winter-pressure or major-incident period, when bed occupancy is above 95%.
2. **Request the full population before rating.** Network discovery must include clinical and device VLANs, and the cloud export must cover every billed account. A clinical-network-only or main-tenant-only view would hide the very assets in H2 and H3, just as the development range and the unmanaged account did at Oriana.
3. **Use a 12-month likelihood horizon based on the hospital's own incident history**, supplemented by sector advisories. Then separate risk owners (clinical and operational executives) from acceptance authority, which needs the hospital's own scheme of delegation, not an assumption carried over from Oriana.

## 5. Two facts to request before finalising a decision

1. **The scheme of delegation:** who may accept clinical-safety risk versus financial risk, and at what thresholds.
2. **Downtime metrics from the last major outage:** hours of EPR downtime, patients diverted and procedures cancelled. These calibrate the impact bands with observed numbers rather than guesses.
