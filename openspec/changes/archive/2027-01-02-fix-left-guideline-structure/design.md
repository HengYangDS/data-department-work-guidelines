# Design

## Context

See [proposal.md](proposal.md). The items are F11, F06, T18 and F47 of
`build/evidence/fix-pending-guideline-faults/recheck-table.md`.

## Goals / Non-Goals

**Goals:**

- Give each moved or renamed statement one owner and one name.

**Non-Goals:**

- Terminology decisions (T1, T2, T3, T8, T10, T11, T14, T16, T19, M4/T5) and the head's
  model text (O2).

## Decisions

### 1. Move the paragraph, do not rewrite it

The keep-and-retire paragraph keeps its words under `Guideline Stewardship`, the section
about the guidelines' own upkeep.

### 2. One label for one section

Every link to `deliver.md#before-acting` reads `Before acting`.

### 3. Say what an Agent is not

The definition names an Agent as a software system under a member's delegation and says it is
not a member.

## Risks / Trade-offs

- A moved paragraph could leave its old section without a transition → the old section ends
  with the L0 warning, which stands on its own.
