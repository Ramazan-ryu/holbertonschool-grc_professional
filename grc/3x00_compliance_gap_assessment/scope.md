# Harborline ISMS Scope and Boundaries

## In-scope services

The proposed ISMS scope covers Harborline’s managed remote-management service for Northstar Healthcare and Cedarfield Logistics, plus the Harborline Internal environment used to operate that service. Included activities are:

- Privileged remote administration through the RMM gateway and agents.
- RMM account lifecycle, local and federated identities, MFA, role assignment and access reviews.
- Backup-job monitoring, restore-test coordination and patch orchestration where contracted.
- Service monitoring, incident handling, client notification and evidence production.
- Staff, policies, tools and suppliers that support those activities.

## Client-facing trust boundaries and dependencies

The RMM gateway authenticates technicians into tooling that can reach two client environments. Northstar and Cedarfield have segregated service queues, but the same Harborline operators and policy engine administer both (D08). The service boundary therefore includes Harborline’s RMM access path, accounts, gateway, client agents, relevant identity-provider connections, service queues and the interfaces used for backup, patch and incident work.

Dependencies include identity-provider services, administrator workstations, account lifecycle processes, logging, ticketing, backup and patch systems, hosting, subprocessors, security governance and trained Service Delivery staff. Client-owned infrastructure may remain outside Harborline’s certification boundary only when its owner and interface are documented.

## Client and processor roles

Northstar Healthcare and Cedarfield Logistics are client environments; Harborline Internal is an internal service environment (EVR-P1-0004.csv; EVR-P1-0007). The DPA identifies Northstar as controller and Harborline as processor for the personal data it describes (D07). Do not assume the same Cedarfield privacy allocation without its DPA or other role evidence.

## Contested exclusions

1. **CEO proposal: exclude all client estates.** Client ownership can support excluding specific infrastructure assets from Harborline’s certified boundary, but it does not remove Harborline’s privileged RMM interface or contracted work from scope. Northstar Annex S §8.2 expressly requires client systems administered through Harborline interfaces to be included in documented risk and trust-boundary analyses. Cedarfield’s schedule also requires Harborline to describe the interface and owner for each excluded component (D02). Evidence that could narrow an asset’s treatment: architecture, contract and access records showing no Harborline access, administration, processing or service dependency for that asset.

2. **CEO proposal: exclude the RMM tool and its local accounts.** D01 permits the approved remote-management tool, including tool-local service identities, but requires individual attribution and quarterly elevated-account review. The RMM population contains local administrators, including RMM-009, RMM-017, RMM-033, RMM-051 and RMM-059; each has MFA not enforced (EVR-P1-0001.csv). Excluding the RMM tool would omit an active client access path. Evidence that could change this position: records showing the tool is no longer used for client service, access has been removed, and no relevant data or control dependency remains.

3. **CEO proposal: exclude backup and patch activities as client responsibilities.** Northstar’s contract includes backup-job monitoring and patch orchestration; Cedarfield purchases patch deployment and encrypted backup verification (D01, D02). Harborline is responsible for tools it operates, not every client-owned infrastructure component (D02). Exclude a specific component only after documenting its owner, interface and Harborline responsibility.

## Evidence and uncertainty

EVR-P1-0001.csv lists 62 enabled RMM accounts; EVR-P1-0002.csv lists 57 federated IDP users and omits the five local RMM administrators above. EVR-P1-0003.csv includes client-named backup and patch records. EVR-P1-0004.csv and portal export EVR-P1-0007 identify three managed environments. These records support the proposed boundary but do not establish that every client asset is mapped to a job or that every control is effective.

NIS2 applicability is treated as an in-scenario assumption because D06 identifies Harborline as an important entity for this fictional exercise. This is not a real-world legal determination. Obtain client asset inventories, service architecture, supplier details, operating access-review records and current backup/patch receipts to refine the boundary and confirm operation.
