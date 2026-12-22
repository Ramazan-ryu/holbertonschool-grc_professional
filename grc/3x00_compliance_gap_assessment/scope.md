# Certification scope: definition and defence

**Prepared by:** ISMS Manager. **Decision needed from:** CEO. **Standard:** ISO/IEC 27001:2022, Clause 4.3.

**Recommendation:** do not exclude "all client estates" as one block. Exclude the assets that clients own and run. Keep in scope every Harborline tool, account, person and process that can reach them.

## 1. Evidence used

| Reference | Population | What it shows |
|---|---|---|
| EVR-P1-0001 (RMM inventory) | 62 accounts: 57 federated, 5 local; 3 environments | All 62 are enabled. 17 are administrators, including all 5 local accounts |
| EVR-P1-0002 (identity provider) | 57 federated identities | 100% MFA enforcement, but no local RMM administrator appears |
| EVR-P1-0003 (backup and patch) | 36 systems, 12 for each environment | 2 failed jobs, 4 systems with no test, patch range 85% to 99% |
| EVR-P1-0004 (service scope) | 3 environments | Northstar, Cedarfield and Harborline Internal are all under "managed remote tooling" |
| D01, D02, D07, D06, D08 | Contracts, DPA, regulatory brief, interview | Obligations and assertions, not proof of live state |

Run time and population hash for each export are on its portal scope receipt.

## 2. Proposed scope statement

> The information security management system covers the remote administration, backup-job monitoring and verification, patch orchestration and incident escalation services that Harborline Managed Services provides to its clients and its own internal environment. It includes the people, processes, identities, remote-management platform and supporting systems used to deliver those services, and the interfaces through which Harborline accesses client environments.

A certificate for this scope would cover Harborline's ISMS. It would **not** certify Northstar, Cedarfield or their systems.

## 3. Included processes and assets

| In scope | Why |
|---|---|
| Remote administration through the RMM platform, management gateway and policy engine | Can change client systems; both clients buy this service (D01, D02) |
| All RMM identities, federated **and local** | The 5 local administrators sit outside the identity provider |
| Identity provider for federated operators | Controls access for 57 of the 62 accounts |
| Backup monitoring and verification, patch orchestration | Contracted services with client-level records |
| Service Desk Portal, service queues and incident escalation | Start of the client and authority notification clocks |
| Harborline Internal managed systems (HAR-01 to HAR-12) | Managed with the same tooling; 2 of the 5 local administrators are here |
| Personal data handled as processor during support | D06 and D07 |
| Governance, supplier management, internal audit and management review | Needed to run the ISMS |

## 4. Exclusions and rationale

| Excluded | Rationale | What stays in scope | Owner outside the boundary |
|---|---|---|---|
| Client-owned infrastructure and applications | Clients own and run them. D02 limits Harborline to the tools it operates | RMM agent, privileged sessions, policies pushed, backup and patch results | Each client. Cedarfield requires a described interface and named owner for each component |
| Client governance, staff and client-managed identities | Harborline has no authority over them | Joiner, mover and leaver requests exchanged with the client | Each client |
| The RMM supplier's internal operations | Harborline cannot run the supplier's controls | Supplier selection, contract, configuration, updates and monitoring | RMM supplier (name not in the pack) |
| Client decisions as controller, including notice to the supervisory authority | GDPR Art 33(1) places this on the controller | Harborline's breach notice and assistance | Each client as controller |

An exclusion removes ownership of the asset. It does not remove the risk at the interface.

## 5. Interfaces and dependencies

| Interface | Type | Trust risk | Accountable at Harborline |
|---|---|---|---|
| RMM gateway to Northstar | Client-facing | 3 local administrators (RMM-009, RMM-033, RMM-051) without enforced MFA | CTO |
| RMM gateway to Cedarfield | Client-facing | No local account in the export, but the policy engine is shared (D08) | CTO |
| Incident contacts: Northstar liaison and Cedarfield security contact | Client-facing | Different triggers and clocks | Director of Service Delivery |
| Audit and record requests | Client-facing | Full exports mix client data | Director of Service Delivery |
| RMM to identity provider | Internal | 5 accounts bypass it | CTO |
| RMM to Harborline Internal | Internal | 2 local administrators (RMM-017, RMM-059) on a shared platform | CTO |
| Service queues to shared operators | Internal | Queues are segregated; operators and policy engine are not (D08) | Director of Service Delivery |
| RMM supplier, identity-provider supplier, backup tooling | Dependency | Supplier failure or compromise affects every environment | CTO |

## 6. Processor roles

- **Northstar:** controller, with Harborline as processor under D07. Data includes endpoint activity logs, account usernames, support requests and limited application data. Duties cover instructions, subprocessor authorization, secure staff access, incident assistance, audit demonstration, and deletion or return.
- **Cedarfield:** D06 describes Harborline as processor for customer-controlled personal data. **No Cedarfield DPA is in the pack.** This is open as GAP-09. The processor role should not be denied because the document is missing.
- **Harborline as controller:** likely for its own staff and account data. The pack does not document this, so it is an assumption.
- ISO certification does not replace the Art 28(3) contract.

## 7. How RMM access moves the boundary

1. The gateway reaches both client environments (D08), so a weakness in the RMM can become a client incident.
2. All 5 local administrators lack enforced MFA and all have a last login in September 2026. They are live access routes, not old records.
3. Among administrators, MFA enforcement is 12 of 17 (70.6%), not the 100% suggested by the identity-provider report.
4. Northstar Annex S §8.2 expressly keeps customer systems administered through privileged interfaces inside the risk and trust-boundary analyses.

The boundary therefore follows **privileged reach**, not asset ownership alone.

## 8. Contested exclusions

### Contest 1: "Exclude all client estates"

- **CEO's case:** fewer assets, a shorter audit and no responsibility for systems Harborline does not own.
- **Challenge:** this would also remove the interface that creates most of the client risk, and conflicts with Annex S §8.2. An auditor can ask how the main service was assessed if its access path is missing.
- **Decision: partly accept.** Client-owned assets stay out. The access path, sessions, policies and service results stay in. This part of the exclusion is defensible because D02 separates Harborline's tools from Cedarfield's infrastructure.

### Contest 2: "Exclude RMM-local accounts as a legacy tool issue"

- **CEO's case:** they are only 5 of 62 accounts, and the identity provider already shows full coverage.
- **Challenge:** they are 5 of 17 administrators and the only group with no enforced MFA. The identity provider cannot see them, so its report cannot support the exclusion.
- **Decision: reject.** All identity kinds are in scope. The accounts can leave scope only by being removed.

### Contest 3: "Exclude Harborline Internal; clients do not buy it"

- **CEO's case:** certify only the client service.
- **Challenge:** EVR-P1-0004 lists it under the same managed tooling, and it holds 2 of the 5 weak administrators. No evidence shows technical separation from the client-facing platform.
- **Decision: reject for now.** Reconsider if separate administration and policy control are demonstrated.

### Contest 4: "Exclude the RMM supplier"

- **Challenge:** the service depends on the supplier's platform.
- **Decision: accept, with conditions.** Its internal operations are out. Supplier risk, contract terms and configuration are in.

## 9. Discrepancies and limits

- **Operator reach:** D08 says the same operators administer both clients. In EVR-P1-0001 every account and owner is listed against one environment only. The `client` field may mean home assignment rather than actual reach. Until this is explained, the scope assumes shared reach, which is the safer reading.
- **Number of environments:** D08 mentions two client environments; the exports list three because Harborline Internal is included.
- **Test meaning:** the scope assumes that `lastTest` is a restore test. The export does not define it.
- Supplier names, physical locations and headcount are not in the evidence and must be added before a certification body can plan the audit.

## 10. What would change this position

| New evidence | Effect |
|---|---|
| RMM permission export proving that each operator can reach only one environment | Weakens the shared-operator argument; the policy engine still needs assessment |
| Architecture evidence of a separate gateway and policy engine for Harborline Internal | Contest 3 could be reversed |
| Local accounts removed, confirmed by a new full-population export | Contest 2 closes; the RMM remains in scope |
| A client asset found to be owned, hosted or run by Harborline | That asset moves into scope |
| A signed Cedarfield document giving a different processing role | Section 6 is revised |
| A new client, tool or service, or a second RMM platform | Boundary and interfaces are reassessed |
| Northstar states in writing that Annex S §8.2 needs a different scope | The scope is revised before Stage 1 |
| An export receipt found to be partial or changed | Conclusions based on it are withdrawn until it is rerun |
