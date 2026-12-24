# First instinct: keep, merge or archive

**Recorded:** 2026-12-24
**Basis:** general knowledge of ISO/IEC 27001 and of what template toolkits usually contain. No DMS identifiers are used.
**Disclosure:** this version was drafted with AI assistance after the P2 exports had been downloaded. It is a reasoned initial triage, not proof of a pre-register guess.
**Rule:** the table is frozen once committed. Corrections go in the comparison section, never in the table.

"Keep" means it probably earns a place as a controlled document. "Merge" means the content is needed but not as a separate file. "Archive" means it probably adds upkeep without supporting a decision.

| # | Toolkit item | Choice | Reason | Uncertainty |
|---|---|---|---|---|
| 1 | ISMS scope statement | Keep | Clause 4.3 requires it; customers will check it | Low |
| 2 | Information security policy | Keep | Clause 5.2 requires it | Low |
| 3 | Risk assessment and treatment method | Keep | Clauses 6.1.2 and 6.1.3 require documented processes | Low |
| 4 | Risk register with treatment plan | Keep | Holds the results that clauses 8.2 and 8.3 need | Low |
| 5 | Statement of Applicability | Keep | Clause 6.1.3 d) requires it | Low |
| 6 | Security objectives plan | Keep | Clause 6.2 requires documented objectives | Medium: could share a file with the metrics |
| 7 | Metrics and KPI workbook | Merge | Belongs beside the objectives it measures | Medium: data sources unknown |
| 8 | ISMS manual | Archive | Usually restates the standard | Medium: a customer may ask for an overview |
| 9 | Context and interested-parties analysis | Merge | Useful scope input, but no separate document is required | Low |
| 10 | Document control procedure | Keep | Clause 7.5 needs working controls; staff need one rule | Medium: the DMS may enforce most of it |
| 11 | Separate record control procedure | Merge | Same process as document control | Low |
| 12 | Internal audit programme and report | Keep | Clause 9.2 requires evidence of both | Low |
| 13 | Internal audit checklist for every clause | Archive | An aid; the auditor can choose the method | Medium: may help a first-time auditor |
| 14 | Management review minutes | Keep | Clause 9.3 requires evidence of results | Low |
| 15 | Corrective action log | Keep | Clause 10.2 requires evidence | Low |
| 16 | Separate preventive action procedure | Archive | Not a separate requirement in the current standard | Low |
| 17 | Supplier security questionnaire | Keep | A managed service provider relies on suppliers | High: depends on risk treatment and the SoA |
| 18 | Backup test template | Keep | Restore tests need consistent records | High: the tooling may already create them |
| 19 | Clean desk policy | Merge | A short rule can sit in acceptable use | High: depends on office and remote working |
| 20 | One policy per Annex A control | Archive | Annex A is a reference set, not a list of required policies | Medium: a few controls need topic-specific rules |

**Totals:** 12 keep, 4 merge, 4 archive.

## Verification plan

The choices above stay as first recorded. This plan lists the evidence to look for and the finding that would change each decision. A changed decision is written in the comparison section, with its source.

| # | Evidence question | What would change the decision |
|---|---|---|
| 1 | Does an approved P1 scope already exist as a controlled document? | Merge if another approved record already holds the full scope |
| 2 | Who approved it, and does it fit the P1 scope? | Merge if a current approved policy already covers it |
| 3 | Do both processes appear in one usable document? | Split only if different teams run each process |
| 4 | Is there a live risk tool that holds the same data? | Archive the template if the tool is the controlled record |
| 5 | Does it use the 2022 controls and justify each decision? | Merge if the risk record already holds a complete statement |
| 6 | Does each objective have an owner, target and measure? | Merge if the metrics record already holds the plan |
| 7 | Who reads it, and where does the data come from? | Keep separately if several teams must update it |
| 8 | Does a customer contract or a process owner need it? | Keep if a contract requires it or staff use it |
| 9 | Is the analysis too long for the scope document? | Keep separately if it has a different owner or review cycle |
| 10 | Which controls does the DMS enforce by itself? | Merge into a short rule if the DMS enforces most of them |
| 11 | Do records follow different retention or access rules? | Keep if records need a distinct process |
| 12 | Are the programme and results already recorded elsewhere? | Merge if one existing audit record covers both |
| 13 | Does the appointed auditor use it? | Keep if the auditor relies on it |
| 14 | Do board or CEO minutes already cover the required topics? | Merge if existing minutes provide the evidence |
| 15 | Does the ticket system record causes and results? | Archive the template if the ticket system is sufficient |
| 16 | Does any contract still ask for it? | Keep only if a contract requires it |
| 17 | Do the risk assessment and SoA select supplier controls? | Archive if no in-scope supplier risk needs it |
| 18 | Does the backup tool already store restore results? | Archive if the tool provides complete records |
| 19 | Is sensitive paper or a shared office in scope? | Keep separately if the risk needs its own rule |
| 20 | Which controls does the SoA select, and which need written rules? | Keep only the individual policies justified by risk, law or contract |

## Later comparison with the full register

Added after reviewing EVR-P2-0001. The table above was not changed.

- **The titles do not match the guess.** The register holds seven repeated families (for example "Risk review Policy" and "Backup testing Template"). No title says scope, Statement of Applicability, internal audit or management review.
- **The bigger problem was control, not volume.** I triaged by usefulness and did not predict that all 140 records would lack an approver and a next review date.
- **Merging was underestimated.** The document map covers clauses 4-10 with 11 core documents, fewer than the 12 "keep" items here.
- **Items 17 and 18 remain conditional.** The map treats them as optional until risk treatment and the SoA select the related controls.
