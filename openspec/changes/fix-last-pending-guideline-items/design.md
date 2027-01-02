# Design

## Context

See [proposal.md](proposal.md). These are the last three items of the pending list; the
owner approved the recommendations on 2027-01-02 ("三项都按推荐改"). O2 still waits for the
department head's recruitment model text.

## Goals / Non-Goals

**Goals:**

- Make the escalation example follow its four-part rule.
- State each of the two human-agent duties once.
- Use one owner classification in `data.md`.

**Non-Goals:**

- Changing any duty, permission or decision rule.
- O2, which needs the head's model text.

## Decisions

### 1. F45: four paragraphs for four parts

The example keeps its facts and becomes four paragraphs: Risk; Impact, with the latest safe
decision time; Containment; Decision, with options, costs, the recommendation, the decision
owner and when they must decide.

### 2. F49: one statement per duty

"The member retains responsibility" stays in the opening sentence of Set the Delegation
Boundary ("People retain direction, authorization, decisions, and responsibility for
consequences"). "The member checks Agent output before submitting" stays in "The person who
calls an Agent owns its context, permissions, verification, and result." The Executing member
row and the closing sentence keep only what they add: the row points to the check, and the
closing sentence says delegation and acceptance neither expand permission nor transfer
responsibility.

### 3. F30: one owner classification

`data.md` already names five responsibilities: Domain, Production, Platform, Governance,
Delivery. The modeling table, the worked change and Own Implementation use those names:

| Old name                                           | Name now                                                  |
| -------------------------------------------------- | --------------------------------------------------------- |
| Business modeling owner (authorized domain owners) | domain owner                                              |
| Data-model owner                                   | domain owner, with one named owner for shared definitions |
| Development owner                                  | production owner                                          |
| Technical owner                                    | platform owner                                            |
| Product owner                                      | governance owner                                          |
| Engineering owners                                 | production and platform owners                            |
| Professional owners                                | domain owners                                             |

Function names (development and production, platform engineering, product governance,
operations and delivery) stay where they name a function from the nine-function table.

## Risks / Trade-offs

- The mapping of engineering owners to production and platform owners and professional
  owners to domain owners is my reading of the responsibilities table; the owner approved it
  with the recommendation and can reverse it.
