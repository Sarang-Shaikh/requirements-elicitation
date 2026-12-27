# Elicitation Plan

> Decide how requirements will be collected before the first meeting. Worked example: AI assistant for a shared operations inbox (illustrative).

## 1. What we need to learn

| # | Question area | Why it matters | Best source |
|---|---|---|---|
| 1 | Current process, step by step | Baseline for the as-is map | Observation, then analysts |
| 2 | Volumes and handling times | Sizing and business case | Reports and logs |
| 3 | Business rules and exceptions | The requirement set | Procedure documents, then SMEs |
| 4 | Systems, data and access | Integration scope | Architects, API specifications |
| 5 | Risk, security and compliance limits | What the solution may never do | Risk and security partners |
| 6 | What good looks like | Acceptance criteria and evals | Team lead, quality checker |

## 2. Technique selection

| Technique | Use when | Strength | Weakness | Used here |
|---|---|---|---|---|
| Document analysis | Procedures, specs and reports exist | Fast, no meeting needed | Documents lag reality | Yes, first |
| Observation | Work is repetitive and screen-based | Shows what people really do | Small sample | Yes, 2 sessions |
| Interview | Knowledge sits with a few people | Depth | 1 viewpoint at a time | Yes, 6 people |
| Workshop | Groups must agree a rule or priority | Decisions in the room | Loud voices dominate | Yes, 4 sessions |
| Sample analysis | Inputs vary, e.g. emails | Real distribution, feeds the eval set | Privacy review needed | Yes, 200 emails |
| Survey | Many users, simple questions | Breadth | Shallow | No |
| Prototype | Users cannot describe what they want | Concrete reactions | Anchors on the first idea | Later |

## 3. Sequence

| Week | Activity | Output |
|---|---|---|
| 1 | Read every document. Absorb before producing | Document register, first question log |
| 1 | Data and sample request sent | Request list with owners |
| 2 | Observation and interviews | As-is map v0.1, pain points |
| 2 to 3 | Workshops 1 to 4 | Rules, exceptions, decisions |
| 3 | Sample analysis | Request-type distribution, edge cases |
| 4 | Playback | Requirements v0.3, open items with owners |
| 5 | Refinement rounds | Requirements v1.0, UAT scenarios |

Rule: read first, ask second. A question the documents already answer wastes the SME's time and your credibility.

## 4. Stakeholder coverage

Map the stakeholders first with the [stakeholder map](stakeholder-map.md): influence, interest, decision rights, preferred channel and risk if missed. Then track coverage of each group below.

| Group | People | Technique | Sessions | Status |
|---|---|---|---|---|
| Operations analysts | 3 | Observation, interview | 4 | Done |
| Team lead | 1 | Interview, workshop | 3 | Done |
| Risk partner | 1 | Interview | 1 | Done |
| Security | 1 | Interview | 1 | Booked |
| Architects | 2 | Workshop | 2 | Done |
| Sponsor | 1 | Playback | 2 | 1 done |

## 5. Output per session

Every session, within 24 hours:

| Output | Format |
|---|---|
| Decisions made | Numbered list, each with who decided |
| Questions answered | Question log updated: ANSWERED, PARTIAL or OPEN |
| New questions | Added to the log with an owner |
| Sources | Document confirmed, verbal confirmed or inferred |
| Actions | Owner and date |

## 6. Risks to the elicitation itself

| Risk | Sign | Response |
|---|---|---|
| SME availability | Sessions moved twice | Shorter sessions, written questions in advance |
| Documents contradict practice | Observation differs from procedure | Record both. Ask which is intended |
| Scope growth in workshops | New use cases raised | Park in a backlog. Do not design in the room |
| Samples delayed by privacy review | Request open over 1 week | Start with synthetic cases, swap in real ones |
| Verbal answers not written down | No source to cite | Send a written confirmation for reply |
