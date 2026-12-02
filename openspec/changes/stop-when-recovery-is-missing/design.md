# Design

## Context

See `proposal.md` (Why). On `f6284505` the charter's Stop and Escalate list has five items
(`docs/charter.md` lines 59 to 66), followed by the sentence on the boundary rule; Stop and Handoff
(`docs/human-agent.md` lines 160 to 162) links the rule and keeps the recovery item for Agents.

## Goals / Non-Goals

**Goals:** one stop list, in the charter, with no item that binds only Agents.

**Non-Goals:** the L2 minimum response and the delegation-time sentence of human–AI collaboration
(lines 42 to 45) stay as they are; the rest of B4b waits for its second Change.

## Decisions

**D1. The item joins the list before its last item, in the words of the old Agent list.** "An
irreversible action lacks authorization or recovery" was the old wording; "lacks authorization" is
covered by boundary 2 through the boundary rule. The item reads "it is irreversible and lacks a
recovery path": "it" is the affected action of the list's lead, as in the first item, and "recovery
path" is the term of execution and delivery and of human–AI collaboration. It takes the list's
action. Alternative: a sentence after the list. Rejected: it would
set a second action beside the list's.

**D2. The Agent-only sentence goes from Stop and Handoff.** With the item in the charter, the
sentence would restate it.

**D3. The two `Unreleased` entries are updated in place.** Their statements that the charter does
not name this situation and that it stays an Agent duty are made untrue here; Contributing step 5
asks this Change to update them rather than add a contradicting entry.

## Risks / Trade-offs

- [A member's work slows] → work correctly treated as L2 already needed the path; work wrongly
  treated as L0 or L1 now costs one exchange with an authorized person before the irreversible step.
- [An Agent's action changes] → an Agent that had to stop and escalate now may ask an authorized
  person to decide instead, as for the other items since `bind-the-stop-rule-for-everyone`. The
  department head accepted this on 2026-12-02 (Q14).
