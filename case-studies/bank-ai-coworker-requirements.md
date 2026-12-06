# Collecting requirements for an AI co-worker at a bank

> Client details are anonymised. This write-up covers how the requirements were collected, not the solution.

| Item | Detail |
|---|---|
| **Engagement** | AI co-worker for a shared operations inbox at a bank |
| **My role** | Business Analyst: discovery, design, requirements and delivery artefacts |
| **Starting point** | A process run by hand, with knowledge spread across documents, screenshots, spreadsheets and SMEs |
| **End point** | 63 functional and 15 non-functional requirements, 19 user stories in 6 epics, 71 UAT checks, 77 developer stories |

## 1. The elicitation problem

The knowledge was spread across procedure documents, spreadsheets, screenshots of live systems, and the heads of the people doing the work. Some of it was written, some only said in meetings, and some had to be worked out by joining 2 sources. Developers needed to know which was which.

## 2. Approach

| # | Step | What it produced |
|---|---|---|
| 1 | Absorb source material in batches before writing anything | Consolidated reference document |
| 2 | Turn gaps into workshop questions | Question list with ANSWERED, PARTIAL or OPEN against each |
| 3 | Ask for data and samples in writing | Data and sample request list, including redacted customer emails |
| 4 | Draft, play back, correct, re-issue | Named versions, each round folding in corrections and new sources |
| 5 | Tag every row by source | Confirmed, inferred or to be confirmed |
| 6 | Convert to delivery artefacts | Requirements register, UAT workbook, API contracts, story map |

## 3. Techniques used

| Technique | Used for |
|---|---|
| Document analysis | Process narrative, business rules, letter templates, system notes |
| Workshops | Rules, exceptions and decisions that needed more than 1 team |
| Sample analysis | Real inbound emails, to design classification and build the eval set |
| Developer questions | Closing build-level details, such as a dynamic placeholder that must not be hardcoded |
| Story mapping | Turning requirements into a backlog the delivery team could size |

## 4. What made it hard

| Challenge | Response |
|---|---|
| 1 unknown gated 3 integrations: how to derive the customer identifier from an email | Logged as 1 blocking question with 1 owner, so 3 teams were not chasing it separately |
| A source document contained a likely copy-and-paste error in a rule | Marked do not build as written and raised. Not silently corrected |
| An important fact was confirmed in a meeting but not in any document | Recorded as verbal confirmed, kept apart from document confirmed, and chased in writing |
| A draft API contract was found to contain 10 inferred items | Introduced a standing inference audit before every handoff |
| Samples needed for classifier design were customer emails | Requested redacted samples through the client's own process |

## 5. Conventions that came out of it

| Convention | Rule |
|---|---|
| Source tags | Every row is confirmed, inferred or to be confirmed |
| Colour | Green for confirmed, amber for inferred or to be confirmed, purple for human gates |
| Verbal vs written | Both valid. Never merged |
| Inference audit | All inferred rows listed on 1 page before handoff |
| Human gate | Drawn on every flow where a person must decide |

## 6. Result in numbers

| Artefact | Size |
|---|---|
| User stories | 19 across 6 epics |
| Functional requirements | 63 |
| Non-functional requirements | 15 |
| UAT checks | 71 across 5 sheets |
| Developer stories mapped to the delivery board | 77 |
| API contracts | 2 |

## 7. Reusable pieces

- [Document analysis and data requests](../kit/document-analysis-and-data-requests.md)
- [Workshop facilitation](../kit/workshop-facilitation.md)
- [Traceability conventions](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/templates/traceability-conventions.md)
- Solution-side write-up: [AI co-workers for a bank](https://github.com/Sarang-Shaikh/case-studies/blob/main/client-work/ai-coworker-bank-inbox.md)
