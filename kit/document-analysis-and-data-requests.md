# Document Analysis and Data Requests

> Read everything before asking anything. Then ask for the data that the documents cannot give you.

## 1. Absorb first, produce on request

| Step | Action | Output |
|---|---|---|
| 1 | Collect every source in batches: procedures, specs, screenshots, spreadsheets, vendor replies | Document register |
| 2 | Read without writing requirements yet | Notes and contradictions |
| 3 | Extract facts, rules, systems, volumes | Fact list with source |
| 4 | List what is missing or contradictory | First question log |
| 5 | Only then draft | Requirements v0.1 |

Drafting before the reading is finished produces confident requirements built on the first document you opened.

## 2. Document register

| ID | Document | Type | Owner | Version | Trust | Used for |
|---|---|---|---|---|---|---|
| D-01 | Process narrative | Procedure | Operations | v2 | High, signed off | As-is map, rules |
| D-02 | Business rules | Rules | Product owner | v3 | High, but 1 suspected error | Functional requirements |
| D-03 | Solution overview | Architecture | Architect | v2.1 | High | Systems of record |
| D-04 | API specifications | OpenAPI | Vendor | 7 files | High, machine readable | Interface contract |
| D-05 | Monthly volume report | Report | Operations | Oct | Medium, manual counts | Sizing |
| D-06 | Screenshots of the case tool | Evidence | Analyst | Dated | Medium | Field list |
| D-07 | Vendor scoping response | Commercial | Vendor | v2 | Low until validated | Estimate review |

Entries are a worked example.

## 3. What to extract

| From | Extract | Tag |
|---|---|---|
| Procedures | Steps, roles, rules, exceptions | Confirmed, document |
| Specifications | Entities, fields, operations, limits | Confirmed, document |
| Screenshots | Fields, mandatory markers, status values | Confirmed, evidence |
| Reports | Volumes, timings, error rates | Confirmed, with date |
| Vendor replies | Commitments, exclusions, assumptions | Confirmed, written |
| Gaps between documents | Contradictions | To be confirmed |
| Your own joining of 2 facts | Inferences | Inferred, flagged |

## 4. Contradiction log

| # | Source A says | Source B says | Impact | Owner | Status |
|---|---|---|---|---|---|
| 1 | Rules v3: non-partner accounts are not cleansed | Extract spec, case H: cleanse | Wrong data changed if built as written | Product owner | Do not build as written. Raised |
| 2 | Procedure: reply within 1 day | Report: median 2.4 days | Target unclear | Team lead | Open |
| 3 | Vendor v1: 100 test hours | Vendor v2: 40 test hours | Risk moved to the client | Sponsor | Challenged |

Never silently correct a source. Log it, raise it, mark it.

## 5. Data and sample request list

| # | Item | Why | Format | Privacy | Owner | Due | Status |
|---|---|---|---|---|---|---|---|
| 1 | 200 inbound emails | Request-type mix, eval set | EML or PDF | Redacted | Ops lead | 12 Dec | 80 received |
| 2 | 3 months of volumes by type | Sizing | CSV | None | Ops lead | 5 Dec | Received |
| 3 | Reply templates | Draft generation | DOCX | None | Team lead | 5 Dec | Received |
| 4 | 20 completed cases end to end | Trace a case across systems | Screenshots | Masked | Analyst | 10 Dec | 12 received |
| 5 | API specifications | Interface contract | OpenAPI | None | Architect | 8 Dec | 1 of 2 |
| 6 | Error and rework log | Exception rates | CSV | None | Team lead | 10 Dec | Requested |

## 6. Good request, bad request

| Bad | Good |
|---|---|
| Can you send some examples? | 200 emails from October, all request types, names and account numbers redacted, by 12 December |
| Any data on volumes? | Count per request type per week, July to September, as CSV |
| Send the API docs | OpenAPI files for the document and customer services, current production version |

A request states what, how many, which period, what format, what privacy treatment, and by when.

## 7. When a specification is large

| Step | Example |
|---|---|
| Count it first | 7 specification files, 218 operations |
| Group by interface | 7 interfaces |
| Mark what your process touches | 31 of 218 operations |
| Document only those in depth | Interface contract |
| Keep a 1-page plain-language summary | For the non-technical sponsor |

Two audiences, 1 source: technical teams get the contract, management gets the summary and the risks.
