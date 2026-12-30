---
subject: data-department-work-guidelines:decision:human-ai-collaboration
role: decision
state: canonical
decision_id: DR-0001
decision_status: accepted
date: 2026-07-12
relations:
  current_owner: ../governance/human-agent.md
---

# DR-0001: Human–AI Collaboration

## Context

The name must cover the working relationship without making a technical entity a
peer in organizational authority. “Human–Agent collaboration” names one
executing or reasoning entity; “human–machine collaboration” emphasizes the
mechanical carrier. The broader relationship must keep human intent,
authorization, judgment, and accountability for consequences clear.

## Decision

Use **human–AI collaboration** for the overall relationship and Agent for a
specific executing or reasoning entity. People set direction and remain
accountable. Intelligence extends their capacity to accomplish the task; judge
its results against reality. The name does not change authorization or
verification duties.

## Alternatives Rejected

- “Human–Agent collaboration” is useful for a specific technical interaction,
  but gives a particular entity the name of the wider relationship.
- “Human–machine collaboration” identifies the carrier without sufficiently
  distinguishing callable intelligence from the accountable person.

## Consequences and Boundary

The [human–AI collaboration](../governance/human-agent.md) rule defines permitted behavior.
An Agent can take on work, but cannot become the organizational authorizer, fact
authority, or person accountable for consequences. The broader name still needs
an explicit delegation boundary; consistent terminology does not prove correct
delegation or acceptance.

## Evidence and Revisit

The original choice is recorded in the historical decision
([GitLab][original-gitlab] · [GitHub][original-github]). The current definition
is in the
[charter](../governance/charter.md) and [human–AI collaboration](../governance/human-agent.md); later
normalization preserves its scope without certifying the original work under the
later OpenSpec lifecycle. Revisit the name if actual use weakens human
accountability or projects cannot apply it accurately. The department head owns
this decision; until 2026-12-01 the record named no one.

[original-gitlab]: http://4358705e2986f0965a8d07ee6cfb92c7.af4b8a395b3e1851cc5b82d01d654646.private-peer.invalid/-/blob/fad08e7379fd8454d9f92775477e0dc98edcb6c0/docs/decisions/2026-07-12-human-intelligence-collaboration.md
[original-github]: https://github.com/HengYangDS/data-department-work-guidelines/blob/fad08e7379fd8454d9f92775477e0dc98edcb6c0/docs/decisions/2026-07-12-human-intelligence-collaboration.md
