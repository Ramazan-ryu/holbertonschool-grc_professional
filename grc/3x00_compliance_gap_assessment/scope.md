# Harborline ISMS scope and boundaries

## Proposed scope

The scope includes Harborline’s managed remote-management service: RMM identity administration, privileged remote administration of client endpoints, access reviews, MFA, backup-job monitoring, patch orchestration, incident escalation, customer evidence requests, service monitoring and continuity.

Trust interfaces include the RMM gateway and agents, tool-local and federated identities, the identity provider, client endpoints, incident contacts, backup/patch systems, ticketing, hosting and relevant subprocessors.

Supporting dependencies include Service Delivery, security governance, HR identity lifecycle, administrator workstation security, logging, backup and patch operations, supplier management, incident response, change control, evidence retention and staff training.

## Client and processor roles

Northstar Healthcare and Cedarfield Logistics are contracted client environments. Harborline Internal is an internal environment. The RMM gateway reaches two client environments; the same Harborline operators and policy engine administer both.

The supplied DPA names Northstar as controller and Harborline as processor for endpoint logs, usernames, support requests and limited application data. Confirm roles separately for Cedarfield before asserting them.

## Contested exclusions

1. **Client estates:** Client-owned infrastructure components can remain outside the certification boundary where the owner and interface are documented. Harborline’s RMM access, identities and contracted work remain in scope. Northstar Annex S §8.2 requires client systems administered through Harborline interfaces to remain in risk/trust-boundary analyses.
2. **RMM platform and local accounts:** Harborline operates the tool and permits local service identities. Five enabled local administrators lack enforced MFA and are absent from the IDP inventory. The platform and its identity controls remain in scope.
3. **Backup and patch operations:** Northstar contracts backup-job monitoring and patch orchestration; Cedarfield purchases patch deployment and encrypted backup verification. Harborline is responsible for tools it operates, not every client-owned infrastructure component. Exclude a component only when owner, interface and responsibility are documented.

Evidence that could change these positions includes architecture and contract records proving that Harborline has no access, administration, processing or dependency for a specific component.

## Open evidence

Use the trusted RMM export and receipts to confirm population, scope and period. Reconcile client assets to backup, restore and patch records. Obtain operating evidence for elevated-account reviews, role-based reviews, restore tests and patch aging.
