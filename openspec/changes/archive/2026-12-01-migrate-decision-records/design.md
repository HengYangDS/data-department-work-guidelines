# Design

## Context

See proposal.md for why. The mapping of each record to the form was prepared read-only against
installed ETHOS 0.2.0-beta.12 and DDWG `e6085fba`; read at `2d450261`.

## Goals / Non-Goals

**Goals:** every record and the index match the form; no ruling changes; DR-0005's current rule has
an owner that the form allows.

**Non-Goals:** new rulings, new records, restored records, or a DDWG check of the form.

## Decisions

### D1. The current owner of each record

| Record | `current_owner` | What holds the decided rule there |
| --- | --- | --- |
| DR-0001 | `../human-agent.md` | The topic's opening and its roles |
| DR-0004 | `../../openspec/README.md` | One active Change carries a material change; ETHOS owns attribution, admission, proof and closeout |
| DR-0005 | `../../openspec/config.yaml` | The two rules this Change adds (D3) |
| DR-0006 | `../../openspec/specs/repository-governance/spec.md` | "Published history changes only by the recorded decision" |
| DR-0007 | `../../openspec/specs/guidance-discovery/spec.md` | "Unique normative owner" |

### D2. Who decided

The form asks Evidence and Revisit to name who decided, by role. DR-0006 and DR-0007 name the
repository owner and the department head. DR-0005's Context said the direction came from the user,
the repository owner who directs the work here; Context now names that role and its Evidence and
Revisit says so. The role rests on an inference: the commit that wrote DR-0005 (`17f3c57c`) says
only "the user", and the user of the agent sessions in this repository is its owner. DR-0001 and
DR-0004 named no one, nor did their earlier carriers. Asked on 2026-12-01, the repository owner
took both decisions as theirs. DR-0001 therefore names the department head, since it fixes the
department's terms, and DR-0004 the repository owner, since it sets this repository's change
lifecycle; each says that it named no one until then.

DR-0004 names the official OpenSpec workspace and repository governance as owners of the current
rules. Of the two, the workspace page states the decided rule (one active Change carries a material
change; ETHOS owns attribution, admission, proof and closeout), so it is the `current_owner`.

### D3. DR-0005's rule moves to `openspec/config.yaml`

The form says a record never owns current behaviour. ETHOS's own DR-0016 keeps its ruling in its
Decision and names `openspec/config.yaml` as current owner, whose rules state it. DDWG does the
same: one rule for specifications (merge only implemented requirements) and one for tasks (judge
open tasks before archive, keep a withdrawn task's line marked `Withdrawn by DR-0005 (...)`). The
mark keeps "DR-0005", since generalising it would change the ruling. The operative text then
stands in the record as the reason and in the configuration as the current rule; cutting the
record's Decision to a pointer would exceed the one-time change the form allows.

### D4. The index

Rows for DR-0002 and DR-0003 cite `25d8a3bd` and `816309a4`, the parents of their removals
`056c1b00` and `f4242fb5` (both 2026-09-25). Both precede the first commit that DR-0006's rewrite
changes, so the ids survive it. DR-0003's own title is in Chinese; its row takes the English name
of its file and says so. DR-0002 was already superseded when it was removed; its row says so.
They return with their status, relation and banner once the repository's ETHOS reads statuses
other than accepted.

## Risks / Trade-offs

- [The installed check does not detect the form] → Acceptance reads each record against the form,
  in review, until ETHOS checks it (requested 2026-12-01).
- [DR-0001 and DR-0004 name a decider that no earlier record named] → The role rests on the
  repository owner taking both decisions as theirs on 2026-12-01, and each record says that it named
  no one until then.
- [The number DR-0004 may have been used twice] → `f4242fb5` removed `DR-0004-ethos-adoption.md`
  (2026-07-12) and added the current DR-0004 (2026-09-25) in one commit. Whether that rewrote one
  decision or gave its number to another is not settled here; a later Change takes it up.
