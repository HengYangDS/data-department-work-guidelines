# Design

## Context

See `proposal.md` (Why). On `566bc7d5`, Assess Fairly keeps five principles; one of them gives every
member two assessors who know the work, chosen by the decision owner, and lets the department head
designate a team lead as the decision owner for a team. The department's functions, six vertical and
three horizontal, are defined in `docs/data.md#ownership-and-change-boundaries`.

## Goals / Non-Goals

**Goals:** the page says who assesses each member as the department head stated it.

**Non-Goals:** the other principles of Assess Fairly, the tiers, promotion's evidence and hiring.

## Decisions

**D1. Who assesses follows the department's structure.** The department head alone assesses each
member of a horizontal function and the lead of each team in a vertical function; every other member
of such a team is assessed by the department head and the team lead together. "Vertical team" is not
a term of `docs/data.md`, which defines functions as areas of responsibility, so the page says "team
in a vertical function". "Horizontal function" links to the functions in `docs/data.md`, where
vertical and horizontal are defined. The reason, that a first-level department lacks the layers for
two assessors for everyone, is the department head's explanation and stays in this record, not on
the page. Alternative: keep two assessors where two exist. Rejected: the department head stated one
structure for the whole department.

**D2. No team lead decides a tier alone.** The department head stays the decision owner for tiers
and promotions, and the clause that let them designate a team lead for a team goes: for the other
members of a team in a vertical function the department head assesses with the team lead, so no tier
rests on a team lead alone.

**D3. Who may see a tier follows.** "Only the member, the assessors, and the decision owner" becomes
"Only the member and those who assess them", since the department head is among the assessors.

**D4. Pages that quoted the old principle follow.** The task map's entry for assessing drops "two
assessors"; the charter's example of a rule that binds a role, which quoted "the decision owner
chooses two assessors who know the work", now quotes "the department head is the decision owner for
tiers and promotions".

## Risks / Trade-offs

- [A tier for a team lead or a member of a horizontal function rests on one person's judgment] → the
  department head stated it; the same tier for the same grade and evidence still binds.

## Migration Plan

None beyond the Changelog. Rollback: revert the Change.
