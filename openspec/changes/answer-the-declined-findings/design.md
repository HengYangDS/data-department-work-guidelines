# Design

## Context

See `proposal.md`. Each fix starts from the review finding and the section it routes to.

## Goals / Non-Goals

**Goals:** every finding that was right is fixed, and the task map says nothing that its section's
current text makes untrue.

**Non-Goals:** changing any topic's text; reopening a finding whose decline still holds.

## Decisions

**D1. An entry says what its section holds, in the section's own subjects.** "Assess a period" names
the two cases of the section's assessors; "Improve a practice" names the proposer as the reader and
the department head or an appointed guideline maintainer as the one who admits and retires.

**D2. Contributing names each state a maintainer can meet.** `passed` delivers; `no_run` and
`unknown` say nothing about the head; `failed` from a cancel with no runner is rerun once.

**D3. Three declines stand.** Repeating promotion's two periods in its entry would state the
section's condition twice; the section owns it. D's English name, "Below the passing line", is the
name released in 10.3.0 and still renders 不及格. An archived task keeps its text;
its evidence is the full proof of the commit that archived it.

## Risks / Trade-offs

- [Longer entries] → each stays one task phrase with at most one clause on who acts.

## Migration Plan

None. Rollback: revert the Change.
