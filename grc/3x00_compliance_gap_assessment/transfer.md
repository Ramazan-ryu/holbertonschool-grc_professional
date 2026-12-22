# Transfer: DORA and ISO/IEC 27001 for a financial services provider

This is a separate, desk-based exercise. No system export or client record was obtained for this organisation. No Harborline or Ledgerline evidence ID is used, because that evidence cannot describe another company.

## 1. Scope

**Assumed organisation:** a fictional EU-authorised payment institution, medium-sized, that uses external ICT providers for hosting and payment processing. It is considering ISO/IEC 27001 certification and has asked whether that would establish compliance with DORA, Regulation (EU) 2022/2554.

**In this analysis:** five DORA requirements mapped to ISO/IEC 27001:2022 clauses and Annex A controls.

**Not covered:** the full DORA text, national supervisory practice, and any finding about actual compliance.

## 2. Assumptions and uncertainties

| Assumption | Why it matters | How to confirm |
|---|---|---|
| It is a financial entity under DORA Art 2(1) | DORA duties would fall on it directly | Authorisation record |
| It is not a microenterprise and is not under the simplified framework of Art 16 | Several duties differ for smaller entities | Headcount, turnover and licence type |
| At least one ICT service supports a critical or important function | Art 30(3) applies only then | Function and service classification |
| It has not been selected for threat-led penetration testing | Art 26 applies to identified entities | Letter from the competent authority |
| The ISO scope is not yet approved | A partial scope could omit DORA-relevant functions | Draft scope statement |

**Uncertain:** which competent authority applies and what it expects locally. EU proposals to simplify incident reporting were still under negotiation in late 2026, so reporting routes should be checked before use.

## 3. Mapping types

The type describes the DORA requirement compared with the ISO requirement.

- **Equivalent:** same duty, trigger and evidence.
- **Narrower:** same subject, but DORA is more specific.
- **Broader:** DORA covers the ISO requirement and more.
- **Related:** shared subject, but a different duty or result.
- **Supporting:** ISO work produces useful input but does not perform the DORA duty.

## 4. Five mappings

Each mapping cites the exact DORA provision, the exact ISO/IEC 27001:2022 clause or Annex A control, and one type from section 3. Requirements are paraphrased.

| # | DORA provision | ISO/IEC 27001:2022 reference | Type |
|---|---|---|---|
| M1 | Art 5(2)(a), (d), (e) and (f) | Clauses 5.1 and 5.3; Annex A 5.4 | **Broader** |
| M2 | Art 19(4)(a), (b) and (c) | Annex A 5.5, 5.24, 5.25 and 5.26 | **Related** |
| M3 | Art 24(6) | Annex A 8.8 and 8.29 | **Narrower** |
| M4 | Art 28(3) | Annex A 5.9, 5.19 and 5.22 | **Supporting** |
| M5 | Art 30(2)(a) to (i) | Annex A 5.20 | **Narrower** |

None of the five is equivalent.

### M1. Management body responsibility: broader

- **DORA Art 5(2):** the management body bears ultimate responsibility for ICT risk (a), sets and approves the digital operational resilience strategy (d), approves the ICT business continuity policy and response and recovery plans (e), and approves ICT internal audit plans (f).
- **ISO:** Clause 5.1 (leadership and commitment), Clause 5.3 (roles, responsibilities and authorities) and Annex A 5.4 (management responsibilities).
- **Why this type:** ISO covers leadership and assigned roles. DORA covers these and adds named approvals that the management body must give.
- **DORA evidence needed:** management body minutes approving each item in points (d), (e) and (f).

### M2. Major incident reporting: related

- **DORA Art 19(4):** send the competent authority an initial notification (a), an intermediate report (b) and a final report (c) for a major ICT-related incident. Art 18(1) sets the classification criteria.
- **ISO:** Annex A 5.5 (contact with authorities), 5.24 (incident management planning and preparation), 5.25 (assessment and decision on events) and 5.26 (response to incidents).
- **Why this type:** both deal with incidents, but the ISO controls contain no three-stage report, Art 18 criteria or statutory deadline.
- **DORA evidence needed:** the classification record and all submitted reports with times.

### M3. Yearly testing: narrower

- **DORA Art 24(6):** at least once a year, carry out appropriate tests on all ICT systems and applications that support critical or important functions. This applies to entities other than microenterprises.
- **ISO:** Annex A 8.8 (management of technical vulnerabilities) and 8.29 (security testing in development and acceptance).
- **Why this type:** ISO supports testing generally and leaves the frequency to the organisation. DORA fixes a minimum frequency and the systems to be tested.
- **DORA evidence needed:** the list of critical systems, the yearly test plan, results and validated fixes.

### M4. Register of information: supporting

- **DORA Art 28(3):** keep an up-to-date register of all contractual arrangements for ICT services, separate those that support critical or important functions, and report to the competent authority at least yearly.
- **ISO:** Annex A 5.9 (inventory of information and other associated assets), 5.19 (information security in supplier relationships) and 5.22 (monitoring, review and change management of supplier services).
- **Why this type:** ISO inventories and supplier records can supply data for the register. They do not create the register or report it.
- **DORA evidence needed:** the complete register, reconciled to signed contracts and payments.

### M5. ICT contract terms: narrower

- **DORA Art 30(2):** contracts must include a service description and subcontracting conditions (a), locations of services and data (b), data protection (c), data access and return (d), service levels (e), incident assistance (f), cooperation with authorities (g), termination rights (h), and participation in awareness and resilience training (i). Art 30(3) adds terms for critical or important functions.
- **ISO:** Annex A 5.20 (addressing information security within supplier agreements).
- **Why this type:** A 5.20 asks for relevant security requirements to be agreed with each supplier. DORA prescribes the list of terms.
- **DORA evidence needed:** a point-by-point review of each ICT contract against Art 30(2)(a) to (i).

### Timing example for M2

The initial notification is due within 4 hours of classifying the incident as major and no later than 24 hours after becoming aware of it. If classification happens only after those 24 hours, the 4-hour limit runs from classification. An ISO incident procedure can pass an audit without either limit unless the organisation adds them.

## 5. Why certification alone cannot establish DORA compliance

1. **Different basis.** ISO/IEC 27001 is voluntary. DORA is directly applicable EU law.
2. **Different judge.** A certification body audits a sample against the standard. A competent authority supervises compliance with DORA.
3. **Different boundary.** The organisation defines its ISO scope. DORA applies to the financial entity and its ICT-supported functions.
4. **Different flexibility.** Annex A controls can be excluded with justification in the SoA. A DORA duty cannot be removed that way.
5. **Missing outputs.** A certificate contains no register of information, major-incident report or yearly test of every critical system.

## 6. Decision

**Use ISO/IEC 27001 as the management-system base, but do not claim DORA compliance from the certificate.** Run a separate DORA gap assessment with its own owners and evidence.

| Priority | Action | Owner |
|---|---|---|
| 1 | Confirm entity type and classify critical or important functions | Compliance Officer |
| 2 | Build and reconcile the register of information | Third-Party Risk Manager |
| 3 | Add DORA classification and reporting times to the incident procedure, then exercise it | Head of ICT Operations |
| 4 | Review contracts against Art 30, starting with critical services | Legal Counsel |
| 5 | Approve the yearly test plan and the ICT risk framework | Management body |

**Approved external wording:** "Our ISMS is certified for the stated scope. DORA compliance is assessed separately."

## 7. Evidence that would overturn or change the decision

| New evidence | Change |
|---|---|
| The organisation is outside DORA Art 2, or is only an ICT supplier to financial entities | Direct duties are removed; contract duties from customers are assessed instead |
| It is a microenterprise or qualifies under Art 16 | Mappings M1 and M3 are redone under the lighter rules |
| No ICT service supports a critical or important function | Art 30(3) and the Art 24(6) population are reduced; Art 30(2) remains |
| The authority selects it for threat-led penetration testing | Arts 26 and 27 are added |
| A legal act or the authority formally accepts certification as proof of a named DORA requirement | The mapping for that requirement is reviewed, not the whole conclusion |
| The ISMS is shown to contain every DORA output, with dated records | ISO evidence can be reused, but the basis is those records, not the certificate |
| DORA reporting rules are amended | Mapping M2 and its times are updated |

## 8. Method carried over

The approach is the same as in the first project: identify the role, separate law from contract and voluntary standard, compare trigger, recipient, clock and evidence, then choose a mapping type. The facts, owners and conclusions here are new.

## 9. References

- Regulation (EU) 2022/2554 (DORA), Arts 2(1), 5(2), 16, 18(1), 19(4), 24(6), 26, 28(3), 30(2) and 30(3).
- Commission Delegated Regulation (EU) 2025/301 (time limits for major incident reports).
- ISO/IEC 27001:2022, Clauses 5.1 and 5.3; Annex A 5.4, 5.5, 5.9, 5.19, 5.20, 5.22, 5.24, 5.25, 5.26, 8.8 and 8.29.

This is a training analysis, not legal advice.
