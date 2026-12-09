# instinct.md: Initial Decision-Right Assumptions (Task 0)

**Prepared by:** GRC Lead, Corvant Logistics
**For:** Nadia Hartmann, Head of Information Security
**Status:** Tentative. Written before opening the P2 pack or the Service Desk Portal. No evidence was consulted.

## Working assumptions

- Governance (evaluate, direct, monitor) belongs to the board and to any committee the board explicitly mandates. Management executes.
- Each decision has exactly one accountable authority. Others recommend, are consulted, execute or provide assurance.
- A job title is not proof of delegated authority. Every allocation below must later be confirmed against the delegation of authority, the board decision of 20 November 2026 and live records.
- The person who operates a system should normally execute decisions about it, not approve them.

## Decision table

| # | Decision | Who should decide (accountable) | Who should execute | Uncertainty that could change the allocation |
|---|----------|---------------------------------|--------------------|----------------------------------------------|
| 1 | Approve the annual security strategy | Board, on the CEO's recommendation (drafted by the Head of Information Security) | Head of Information Security, through the executive team | Whether the board delegated strategy approval to the CEO or to a committee in its 20 November 2026 decision. |
| 2 | Accept a material cyber risk above an operational manager's normal limit | CEO, or the executive named for that amount in the delegation of authority; Head of IS recommends | Business risk owner applies and monitors the treatment; GRC records it in the risk register | The actual monetary threshold, whether the current delegation is still valid, and whether the CFO holds the financial authority for amounts of that size. |
| 3 | Approve a routine patch deployment | Change management, under a pre-approved standard-change category owned by the IT Director | IT operations | Whether "routine" is formally defined as a standard change. A patch to customer-data systems may need to be treated as a normal change. |
| 4 | Authorise an urgent high-risk production change | Emergency change board (chair named in advance, never the requester), with full retrospective review | IT operations engineer | Whether the emergency procedure allows retrospective approval, within what time window, and who is available to approve out of hours. |
| 5 | Stop a release that has an open critical finding | Head of Information Security holds the stop authority; only the CEO can override it, with a recorded risk acceptance | Release manager under the IT Director halts the deployment | Whether the Head of IS has executive standing to stop the business, and how "critical" is defined. |
| 6 | Decide who can sponsor vendor privileged access | Head of Information Security approves the rule and each sponsorship; the sponsor must be a named Corvant contract owner | IT Director's identity team provisions time-bound accounts and removes them | What the Norvik contract actually permits, and whether privileged access must be just-in-time rather than standing. |
| 7 | Trigger a customer-data incident escalation | Rule-based trigger on classification; Head of Information Security is accountable for escalating to the CEO; CEO, advised by General Counsel, decides on customer notification | Service Desk incident manager | Who classifies the incident, when the clock starts if it is first misclassified, and what notice period customer contracts (such as Halden's) require. |
| 8 | Require management to report on risk treatment progress | Board, directly or through a mandated security committee (monitor function) | CEO and executive team report; Head of IS compiles the evidence | Whether the committee actually meets with quorum, and which measures it will accept as evidence of progress. |

## How this differs from my P1 `governance.drawio`

My P1 governance.drawio mainly drew reporting lines: who reports to whom, with the Head of Information Security and a steering group placed under the executive team. It implied that a reporting line carries decision authority. This tentative model separates those two things. It allocates each decision to one accountable authority and keeps execution with the people who operate systems, so the IT Director executes patches, changes and access removal but does not approve his own high-risk work. It also moves material risk acceptance and release stop upward to named executives instead of leaving them with an unspecified "steering group". Finally, it treats the board's role as evaluate, direct and monitor, including requiring progress reports, which P1 showed only as a box at the top. The weakest points are the monetary threshold for risk acceptance, the Head of IS's actual standing, and whether the steering group can meet with quorum. I expect the evidence to change at least one of these.
