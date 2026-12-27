# Stakeholder Map

> Map who matters before the first interview: influence, interest, decision rights, channel and the risk if they are missed. Worked example: AI assistant for a shared operations inbox (illustrative).

## 1. How to use it

| Step | Action | Output |
|---|---|---|
| 1 | List every role that does, approves, funds, supports or is affected by the work | Long list of roles |
| 2 | Score influence and interest from 1 (low) to 5 (high) | Position on the grid |
| 3 | Record decision rights, preferred channel and risk if missed | Register in section 4 |
| 4 | Check the map with the sponsor and the team lead | Corrections and missing roles |
| 5 | Feed the map into the [elicitation plan](elicitation-plan.md) | Technique and sessions per group |

Rule: map roles, not names. Add names in a private working copy, never in a shared repository.

## 2. Scoring guide

| Score | Influence: can they change the outcome? | Interest: how much does the outcome change their work? |
|---|---|---|
| 1 | No say. Informed after the fact | No change to their work |
| 2 | Can raise concerns through someone else | Minor change, a few times a month |
| 3 | Consulted. Their objection slows a decision | Regular change to part of their work |
| 4 | Must agree before a decision in their area | Daily change to their work |
| 5 | Can approve, fund or stop the work | Their role or targets depend on it |

A score of 4 or 5 counts as high. A score of 1 to 3 counts as low.

## 3. Influence and interest grid

| Influence | Low interest (1 to 3) | High interest (4 to 5) |
|---|---|---|
| High (4 to 5) | Keep satisfied: short, focused sessions on their limits | Manage closely: involve in decisions and playbacks |
| Low (1 to 3) | Monitor: inform at milestones | Keep informed: use their detailed knowledge, show them the result |

| Quadrant | Typical technique | Contact frequency | Common mistake |
|---|---|---|---|
| Manage closely | Interview, workshop, playback | Weekly | Asking for decisions without a draft |
| Keep satisfied | 1 focused interview, written confirmation | At each decision in their area | Leaving them until sign-off |
| Keep informed | Observation, interview, prototype review | Every 1 to 2 weeks | Treating low influence as low value |
| Monitor | Written update | At milestones | Forgetting to re-score when scope changes |

## 4. Worked example: stakeholder register

All roles, scores and risks below are illustrative.

| # | Role | Influence (1 to 5) | Interest (1 to 5) | Quadrant | Decision rights | Preferred channel | Risk if missed |
|---|---|---|---|---|---|---|---|
| 1 | Sponsor | 5 | 4 | Manage closely | Approves scope, budget and go-live | 30-minute playback every 2 weeks | Scope agreed by the team is rejected at sign-off |
| 2 | Team lead | 4 | 5 | Manage closely | Decides process changes and priorities for the team | Weekly 1 to 1, workshops | Requirements describe the procedure, not the real work |
| 3 | Risk partner | 5 | 2 | Keep satisfied | Can stop go-live on a risk or compliance ground | 1 interview, then written questions | A control is found late and forces rework |
| 4 | Security | 4 | 2 | Keep satisfied | Approves data access and integration design | 1 interview, then design review | Access request is refused after the build starts |
| 5 | Architects | 4 | 3 | Keep satisfied | Decide integration pattern and system changes | Workshop with diagrams on screen | The design assumes an interface that does not exist |
| 6 | Operations analysts | 2 | 5 | Keep informed | None. Recommend only | Observation at their desk, short interviews | Exceptions and workarounds are never captured |
| 7 | Quality checker | 2 | 4 | Keep informed | None. Advises on what a correct answer looks like | Interview, sample review | Acceptance criteria do not match how quality is judged |
| 8 | Data owner | 3 | 2 | Monitor | Approves release of reports and samples | Written request with a due date | Baseline figures arrive after the business case is due |
| 9 | Service desk | 1 | 3 | Monitor | None | Written update at milestones | Support is not ready for questions at go-live |
| 10 | Customers of the inbox | 1 | 3 | Monitor | None. Represented by the team lead | n/a | Reply quality drops and nobody is asked |

## 5. The example on the grid

Each point is a role from the register. Positions are approximate. Scores of 1 to 3 sit in the low half and scores of 4 and 5 sit in the high half.

```mermaid
quadrantChart
    title Stakeholder map (illustrative)
    x-axis Low interest --> High interest
    y-axis Low influence --> High influence
    quadrant-1 Manage closely
    quadrant-2 Keep satisfied
    quadrant-3 Monitor
    quadrant-4 Keep informed
    Sponsor: [0.65, 0.9]
    Team lead: [0.82, 0.65]
    Risk partner: [0.25, 0.9]
    Security: [0.25, 0.65]
    Architects: [0.4, 0.65]
    Operations analysts: [0.82, 0.25]
    Quality checker: [0.65, 0.25]
    Data owner: [0.25, 0.4]
    Service desk: [0.38, 0.08]
    Customers of the inbox: [0.45, 0.16]
```

## 6. From map to plan

| Quadrant | Roles in the example | What goes into the elicitation plan |
|---|---|---|
| Manage closely | Sponsor, team lead | Booked first. Playback dates fixed in week 1 |
| Keep satisfied | Risk partner, security, architects | 1 session each before workshops start, with questions sent in advance |
| Keep informed | Operations analysts, quality checker | Observation and interviews in week 2. Shown the draft before the sponsor |
| Monitor | Data owner, service desk, customers of the inbox | Data request in week 1. Written updates at milestones |

The groups and session counts are tracked in the [stakeholder coverage table](elicitation-plan.md#4-stakeholder-coverage). Question sets by role are in the [interview guide](interview-guide.md).

## 7. Checks before the first interview

- [x] Every role in the as-is process appears on the map
- [x] Each decision in scope has 1 role with the right to make it
- [x] Roles that can stop the work (risk, security) are mapped, even if their interest is low
- [x] Preferred channel confirmed with the person, not assumed
- [x] Sponsor and team lead have reviewed the map
- [x] A date is set to re-score the map when scope changes

## 8. Blank template

Copy the header and add 1 row per role.

```text
| # | Role | Influence (1 to 5) | Interest (1 to 5) | Quadrant | Decision rights | Preferred channel | Risk if missed |
|---|---|---|---|---|---|---|---|
```
