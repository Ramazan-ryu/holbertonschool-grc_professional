# Diagnosis — Corvant P1 evidence review

## Evidence table

| Draft claim or assumption | Source / evidence ID | Verified observation | Population and scope | Why it matters |
|---|---|---|---|---|
| “94% MFA” represents Corvant’s workforce | EVR-P1-0019 (repeat of EVR-P1-0007 and EVR-P1-0004 with same complete population and SHA-256; SHA-256 `f03a7df497f272f60ab6e0d29d78aaef35a9648a4c312d8e6915cbd12f34d08d`) | 51 of 60 accounts were registered at extraction (85%). Office/Other was 47/50 (94%); Warehouse supervisors were 4/10 (40%). | The export explicitly includes Office and Warehouse OUs; extraction time 2026-11-04 09:00 UTC. | The 94% figure is true only for Office/Other. Applying it to the complete exported population conceals a substantial warehouse gap. |
| Privileged membership can be understood from direct members alone | EVR-P1-0002 and repeat exports EVR-P1-0008 / EVR-P1-0010 / EVR-P1-0013 / EVR-P1-0020 (direct; SHA-256 `030e65dc2f23fe421153fc62fe45e5fd1409415c8aaad59818d9f311c858c315`); EVR-P1-0021 (repeat of EVR-P1-0005, effective nested-expanded membership; SHA-256 `73290c843ad97c3e1b469fda26b8ecccb5a2a53be6af4d4eb3fb63ecec4fb397`) | Direct export returned 10 rows: nine named Corvant user accounts and the `Arkwell-Operators` group. The effective export returned 11 user accounts, including two Arkwell accounts inherited through that nested group: one partner account and one shared account. | Domain Admins; EVR-P1-0021 states effective membership with nested expansion. Account type, company, enabled state, and membership path are included. | A direct-only view omits effective privileged identities. External partner and shared accounts increase accountability and third-party access exposure; they require explicit ownership and review. |
| Access reviews were performed, or never performed | EVR-P1-0022 (same records and SHA-256 as EVR-P1-0006; SHA-256 `42b0e0f366aca6fe139e1cc4df41733a37f781482e973b5cb1df1590b6cbca91`) | 72 tickets were returned; none has type “Access review.” The other returned types are endpoint issue, network change, and password reset. | Ticket types requested included Access review, Endpoint issue, Network change, and Password reset; opened between 2025-01-01 and 2026-12-31. | This supports only that no matching access-review ticket was found in this export and its requested window. It does not establish that no review occurred outside the service desk or was not recorded as another ticket type. |

## Warehouse-supervisor MFA

The export includes all 10 warehouse-supervisor accounts in the Warehouse OU. Six were not registered at the 2026-11-04 extraction. The full-population result is 51/60 (85%), while the 94% headline corresponds to Office/Other alone. The observed state is a registration gap; this export does not establish whether a separate compensating control exists or whether MFA enforcement is configured.

## Privileged access

The effective Domain Admins population in EVR-P1-0021 is 11 user accounts. Nine named Corvant accounts are direct members. Two accounts are inherited through `Arkwell-Operators`: an Arkwell partner account and an Arkwell shared account. These are effective members even though they are not direct users in EVR-P1-0002. The export establishes membership and account attributes at extraction, not business justification, current human custody of the shared credential, or whether access is actively used.

## Access-review evidence position

EVR-P1-0022 contains no tickets of type “Access review” in its stated date range. The defensible conclusion is “no access-review ticket was found in the returned service-desk records for the requested types and window.” This is not proof that reviews never happened; reviews could have occurred outside the service desk or been classified differently. The export’s stated window is 2025-01-01 through 2026-12-31, so conclusions should remain tied to that scope.

## Halden contractual obligations and optional improvements

The contract annex and the rest of the artifact pack were not present in the workspace when this diagnosis was prepared. I therefore cannot identify or characterize Halden’s four mandatory actions, their exact wording, evidence requirements, or deadline from source documents. Optional improvements elsewhere in the pack also cannot be distinguished from contractual requirements yet. Obtain and cite the annex and related document IDs before making a compliance conclusion; do not infer obligations from portal headlines or this task description.

## Consequential discrepancies and assessment limits

1. The 94% MFA headline describes Office/Other, not all exported accounts; the complete export shows 85% overall and 40% among warehouse supervisors.
2. Direct membership omits nested effective access; the complete Domain Admins export includes two Arkwell identities, one shared.
3. No access-review tickets appear in the requested export, which indicates an evidence-recording gap in that scope, not proof that reviews never occurred.

A current assessment of contractual compliance and funded remediation depends on the missing contract annex, draft strategy, organization material, CFO correspondence, and initiative data. Evidence here establishes exported state and scope only; it does not establish control effectiveness, business authorization, or compensating controls.
