# Stakeholder Interview Guide

> 45 minutes, 1 person, 1 purpose. Question sets by role, plus how to turn answers into requirements.

## 1. Structure

| Minutes | Part | Goal |
|---|---|---|
| 0 to 5 | Context | Why we are talking, what happens with the answers |
| 5 to 20 | Their work today | Facts: steps, volumes, tools |
| 20 to 35 | Problems and exceptions | Where it breaks and how often |
| 35 to 42 | Success and limits | What good looks like, what must never happen |
| 42 to 45 | Close | Who else to speak to, documents to send |

## 2. Question sets

### Person who does the work

| # | Question | Listening for |
|---|---|---|
| 1 | Walk me through the last one you handled | Real steps, not the procedure |
| 2 | Which systems did you open, in what order? | Integration scope |
| 3 | How many of these in a day? How long does each take? | Volume and touch time |
| 4 | Which ones take much longer? Why? | Exceptions |
| 5 | What do you copy and paste between screens? | Automation candidates |
| 6 | What do you check that nobody asked you to? | Unwritten controls |
| 7 | What would you never trust a system to do here? | Human review points |

### Team lead

| # | Question | Listening for |
|---|---|---|
| 1 | How do you know the team had a good week? | Existing measures |
| 2 | What goes wrong most often? | Priority pain points |
| 3 | Where does work queue? | Wait time |
| 4 | Which cases get escalated to you? | Authority rules |
| 5 | What changed in the last year? | Stability of the rules |

### Sponsor

| # | Question | Listening for |
|---|---|---|
| 1 | What decision will this project let you make or stop making? | Real objective |
| 2 | What number has to move, and by when? | Success measure |
| 3 | What would make you stop the project? | Constraints |
| 4 | Who has to say yes before go-live? | Sign-off path |

### Risk, security or compliance

| # | Question | Listening for |
|---|---|---|
| 1 | Which data may leave this system, and to where? | Data boundaries |
| 2 | What must be logged and kept, for how long? | Audit requirements |
| 3 | Which actions always need a person? | Mandatory human gates |
| 4 | What evidence do you need before sign-off? | Test and assurance scope |

### Architect or system owner

| # | Question | Listening for |
|---|---|---|
| 1 | Which system is the record for this data? | System of record |
| 2 | Is there an API? Is it documented? What are the limits? | Integration feasibility |
| 3 | What breaks if we call it 600 times a minute? | Non-functional limits |
| 4 | What is changing on your roadmap? | Dependencies |

## 3. From answer to requirement

| They said | Type | Becomes |
|---|---|---|
| I always check the account is not closed first | Unwritten rule | BR: closed accounts are routed to manual handling |
| About 350 a day, more on Mondays | Volume | NFR: 600 per day peak |
| It takes ages when the reference is missing | Exception | FR: missing identifier goes to manual queue with reason |
| Audit would want to see who approved it | Compliance | NFR: approver and time stored for every reply |
| I would not let it send anything itself | Limit | Constraint: no automatic send in stage 1 |

## 4. Rules

1. Ask for the last real case, not the typical one.
2. Ask how often for every problem. A number turns a complaint into a priority.
3. Never ask what do you want the system to do first. Ask what they do today.
4. Write down exact words for rules. Paraphrase later.
5. End every interview by asking who would disagree with what they said.

## 5. Interview log

| # | Role | Date | Rules found | Questions closed | New questions | Follow-up |
|---|---|---|---|---|---|---|
| 1 | Analyst | 3 Nov | 6 | 4 | 3 | Send 5 sample cases |
| 2 | Team lead | 4 Nov | 3 | 5 | 2 | Share weekly report |
| 3 | Risk partner | 6 Nov | 4 | 3 | 1 | Confirm retention in writing |

Log entries are a worked example.
