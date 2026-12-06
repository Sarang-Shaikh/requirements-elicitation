# Aligning 3 parties on an integration: requirements through an intermediary

> Client details are anonymised. This write-up covers how requirements were collected when the analyst does not talk to the vendors directly.

| Item | Detail |
|---|---|
| **Engagement** | Self-service ordering platform for a European fuel and EV charging retailer, about 60 stations |
| **Parties** | The client, a middleware and till supplier, and a self-service platform vendor |
| **My role** | PM and BA consultant, engagement lead. Intermediary and producer of all documentation and analysis |
| **Constraint** | The sponsor is non-technical and I do not contact vendors directly. Everything travels through documents |

## 1. The elicitation problem

Three organisations had to agree 1 interface. Each held part of the truth: the client knew the business, the middleware supplier knew the tills and the ERP, the platform vendor knew its own API. There was no single meeting where requirements could be asked for and answered, so the documents had to do the asking.

## 2. Approach

| # | Step | What it produced |
|---|---|---|
| 1 | Collect raw evidence in batches: API specifications, screenshots, vendor responses | Evidence base |
| 2 | Extract findings and keep an open-question list | Questions and concerns document per vendor |
| 3 | Consolidate the platform vendor's 7 OpenAPI specification files | Full API reference: 218 operations across 7 interfaces |
| 4 | Define what the middleware must do against that API | Solution data model and interface contract |
| 5 | Write the same facts at 2 depths | Technical pack, and a plain-language summary for all 3 parties |
| 6 | Review the supplier's scoping response line by line | Gap and commercial findings |
| 7 | Call a verdict once the evidence is enough | Decided position, not a list of options |

## 3. Fixed constraints stated up front

Every vendor was assessed against the same 3 architectural constraints, so requirements conversations did not reopen them.

| # | Constraint |
|---|---|
| 1 | The ERP is a passive system of record |
| 2 | All integrations go through the middleware layer |
| 3 | Loyalty runs through the client's existing scheme |

## 4. What the scoping response review found

| Finding | Why it is a requirements issue |
|---|---|
| Most of the reduction in hours came from testing | Acceptance evidence was being removed, not effort |
| The recurring licence per station was the significant figure | Total cost depends on a unit that must be defined |
| Per access point was undefined | The licence count could double |
| 6 capability areas, including customer identification, were absent | Requirements with no line in the estimate are not being delivered |

## 5. Document conventions that made it work

| Convention | Reason |
|---|---|
| Decided language | A document that says approach prioritised to proceed gets a yes or a no. One that recommends gets a meeting |
| Parties named by role | Each reader finds their own obligations quickly |
| 2 audiences, 1 source | Technical teams get specifications. Management gets risk in plain language |
| Diagrams alongside tables | Mermaid for the flows, tables for the comparisons |
| CSV test and UAT plans | Each requirement has a check both vendors can run |

## 6. Result in numbers

| Item | Count |
|---|---|
| OpenAPI specification files consolidated | 7 |
| API operations documented | 218 across 7 interfaces |
| Ordering vendors evaluated against the constraints | 5 |
| Capability gaps found in the supplier estimate | 6 |
| Parties working from the same pack | 3 |

## 7. Reusable pieces

- [Document analysis and data requests](../kit/document-analysis-and-data-requests.md), section 7: when a specification is large
- [Vendor evaluation scorecard](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/templates/vendor-evaluation-scorecard.md)
- Solution-side write-up: [Fuel and EV retailer modernisation](https://github.com/Sarang-Shaikh/case-studies/blob/main/client-work/energy-retail-modernisation.md)
