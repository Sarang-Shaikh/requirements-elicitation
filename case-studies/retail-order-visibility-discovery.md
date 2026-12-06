# Discovery for unified order visibility at a retailer

> Client details are anonymised. This write-up covers how the problem was established and the requirements collected.

| Item | Detail |
|---|---|
| **Engagement** | Where-is-my-order contact reduction at an Australian furniture and homewares retailer |
| **My role** | Project lead, product and business analysis |
| **Starting belief in the business** | Customers call because they have no order information |
| **What the evidence showed** | Basic information existed. Stale, expiring and hidden states drove the calls |

## 1. The elicitation problem

Everyone agreed contact volume was too high. There were 3 different explanations, held by customer experience, digital systems and operations. Each was partly right. Requirements written from any 1 of them would have fixed the wrong thing.

## 2. Approach

| # | Step | What it produced |
|---|---|---|
| 1 | Start from contact data, not opinions | Contact ratio of 73% against a 5 to 10% benchmark |
| 2 | Segment contacts by order type | 23% of orders, those with 2+ month lead times, caused 54% of contacts |
| 3 | Analyse system documentation across 6+ systems | Status map: what each system knows and when |
| 4 | Speak to stakeholders in 3 functions | 10 stakeholders across customer experience, digital and operations |
| 5 | Test each explanation against the data | Information gap separated from broken promise |
| 6 | Write requirements against the segmented problem | Unified data model and 13 API endpoints |

## 3. The question that changed the scope

**Do customers call because they cannot find information, or because the order is late?**

| If the cause is | The fix is | Owner |
|---|---|---|
| Information not available | Visibility: status, milestones, holds | Digital |
| Promise broken or timing unclear | Better dates and proactive notice | Operations and supply |

Asked of stakeholders and then checked against data, it showed both causes were present in different segments. They became separate requirement groups with separate owners.

## 4. Findings that only came from digging

| Finding | How it was found | Requirement it created |
|---|---|---|
| 98% of SMS automation worked | Message logs | Fix the 2% tail and peak failures, not rebuild messaging |
| Tracking links expired after 24 hours | Walking the customer journey | Links that do not expire |
| Orders on hold were invisible to customers and staff | System documentation | Hold reason shown on the order |
| Port and warehouse milestones lived in spreadsheets | Operations interviews | Milestones captured as data |
| Store-created and web-created accounts did not match | Failed lookups | Account matching rule |
| 3 service models ran under 1 brand | Comparing fulfilment paths | Expectation set per path |

## 5. Techniques used

| Technique | Used for |
|---|---|
| Data analysis | Contact drivers by order type and lead time |
| System documentation analysis | What each of 6+ systems holds |
| Stakeholder interviews | 3 functions, 10 people |
| Journey walk-through | 4 fulfilment pathways from the customer's side |
| Iterative playback | Refining with stakeholder feedback each round |

## 6. Decisions the discovery supported

| Decision | Evidence |
|---|---|
| Treat made-to-order as its own journey | 23% of orders, 54% of contacts |
| 1 market first, the second later | 7 critical unknowns in the second market |
| Build the API before any front end | Portal, helpdesk widget and chatbot all need the same data |
| Target a 30% reduction | Sized from the segments the solution addresses |

## 7. How it was presented

Two audiences from 1 analysis: structured tables and system status maps for implementation teams, and customer-persona narratives with process flows for executives.

## 8. Reusable pieces

- [Elicitation plan](../kit/elicitation-plan.md)
- [Order status enquiry map](https://github.com/Sarang-Shaikh/process-maps/blob/main/maps/order-status-enquiry.md)
- Solution-side write-up: [Unified order visibility](https://github.com/Sarang-Shaikh/case-studies/blob/main/client-work/order-visibility-wismo.md)
