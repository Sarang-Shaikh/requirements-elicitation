# :mag_right: Requirements Elicitation

[![Docs check](https://github.com/Sarang-Shaikh/requirements-elicitation/actions/workflows/docs-check.yml/badge.svg)](https://github.com/Sarang-Shaikh/requirements-elicitation/actions/workflows/docs-check.yml)
![Kit](https://img.shields.io/badge/kit-4%20guides-0F766E?style=flat-square)
![Case studies](https://img.shields.io/badge/case%20studies-3-2563EB?style=flat-square)
![Worked examples](https://img.shields.io/badge/worked%20examples-every%20file-475569?style=flat-square)

How requirements actually get collected: what to read, who to ask, how to run the room, and how to record what you were told so developers can trust it. 4 guides and 3 case studies from real engagements.

## Kit

| Guide | Use it to | Contains |
|---|---|---|
| :spiral_calendar: [Elicitation plan](kit/elicitation-plan.md) | Decide techniques and sequence before the first meeting | 7 techniques compared, 5-week sequence, stakeholder coverage |
| :busts_in_silhouette: [Workshop facilitation](kit/workshop-facilitation.md) | Run a 90-minute session that ends in decisions | Agenda, 7 facilitation moves, 7 rule-finding questions, scorecard |
| :speaking_head: [Interview guide](kit/interview-guide.md) | Get facts from 1 person in 45 minutes | 24 questions across 5 roles, answer-to-requirement table |
| :page_with_curl: [Document analysis and data requests](kit/document-analysis-and-data-requests.md) | Read first, then ask for the right data | Document register, contradiction log, request list |

## Choosing a technique

Pick by the situation, not by habit. Most engagements use 3 or 4 of these in sequence: read first, then ask, then confirm in a room.

| Technique | Use when | Group size | Time cost | Output | Guide |
|---|---|---|---|---|---|
| Document analysis | A system or process already exists and is written down somewhere | 1 analyst | Low: 1 to 3 days | Current-state summary and a question list | [Document analysis and data requests](kit/document-analysis-and-data-requests.md) |
| Data request | You need volumes, error rates or timings, not opinions | 1 analyst, 1 data owner | Low, with a wait of 1 to 2 weeks | Baseline figures | [Document analysis and data requests](kit/document-analysis-and-data-requests.md) |
| Interview | You need depth, candour, or one person's detailed knowledge | 1 to 2 people | Medium: 1 hour each plus write-up | Needs, pain points and rules per role | [Interview guide](kit/interview-guide.md) |
| Workshop | People disagree, or a decision needs several teams in one room | 5 to 10 people | High: half a day of many diaries | Agreed process, decisions and owners | [Workshop facilitation](kit/workshop-facilitation.md) |
| Observation | What people say they do and what they do may differ | 1 to 3 people observed | Medium: half a day per role | Real steps, workarounds and timings | [Elicitation plan](kit/elicitation-plan.md) |
| Survey | You need the same few answers from many people | 30 or more | Low to run, medium to design well | Counts and rankings | [Elicitation plan](kit/elicitation-plan.md) |
| Prototype review | People cannot describe what they want until they see it | 3 to 6 people | Medium: build time plus 1 hour | Corrections to a concrete proposal | [Elicitation plan](kit/elicitation-plan.md) |

| If the problem is | Start with | Then |
|---|---|---|
| Nobody can explain how it works today | Document analysis | Observation |
| Teams tell different stories | Interviews, one team at a time | Workshop to reconcile |
| The numbers are disputed | Data request | Workshop with the data on screen |
| Many users, little time | Survey | 5 follow-up interviews |
| Stakeholders keep changing their minds | Prototype review | Workshop to confirm |

## Case studies

| Case study | Elicitation problem | Result |
|---|---|---|
| :bank: [AI co-worker at a bank](case-studies/bank-ai-coworker-requirements.md) | Knowledge split across documents, screenshots and SMEs, with written, verbal and inferred facts mixed | 63 FRs, 15 NFRs, 71 UAT checks, 77 developer stories, each row tagged by source |
| :package: [Order visibility at a retailer](case-studies/retail-order-visibility-discovery.md) | Competing explanations for high contact volume | 23% of orders found to drive 54% of contacts. Scope split into 2 requirement groups |
| :fuelpump: [3-party integration alignment](case-studies/three-party-integration-alignment.md) | 3 organisations, 1 interface, no direct vendor contact | 218 API operations documented. 6 capability gaps found in a supplier estimate |

## The method in 7 lines

1. Read everything before asking anything.
2. Start from data, not opinions.
3. Ask for the last real case, not the typical one.
4. Bring a draft. People correct faster than they create.
5. Log every question as ANSWERED, PARTIAL or OPEN, with an owner.
6. Tag every statement confirmed, inferred or to be confirmed.
7. Never silently correct a source. Raise it.

## Technique chooser

| Situation | Technique |
|---|---|
| Procedures and specifications exist | Document analysis |
| Work is repetitive and on screen | Observation |
| Knowledge sits with a few people | Interviews |
| Teams must agree a rule | Workshop |
| Inputs vary widely | Sample analysis |
| Parties cannot meet | Structured documents with question lists |

## Related

- [process-maps](https://github.com/Sarang-Shaikh/process-maps): as-is and to-be maps built from this kind of elicitation
- [ba-systems-toolkit](https://github.com/Sarang-Shaikh/ba-systems-toolkit): requirements spec, traceability conventions, workshop question log, UAT pack
- [case-studies](https://github.com/Sarang-Shaikh/case-studies): the solution side of the same engagements

## Author

[Sarang Shaikh](https://github.com/Sarang-Shaikh), AI/ML Product Lead and Technical Business and Systems Analyst, Sydney.
