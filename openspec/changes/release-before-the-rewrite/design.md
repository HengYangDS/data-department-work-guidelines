## Context

See [proposal.md](proposal.md) — Why. The constraints that shape the approach:

- The record form fixes a record at acceptance and gives `updates` and `updated_by` for a part
  another record changes (installed ETHOS's `docs-registry.md`, "The life of a record").
- The publication requirement "Published history changes only by the recorded decision" sets what
  the rewrite keeps; its scenario "A replaced commit is cited" makes the map due once the rewrite
  has been published.
- The Change `cut-release-11-0-0` is active on `dev` at `3049e147`, and its task 3.1 waited for the
  rewrite.
- The pre-rewrite baseline in `build/evidence/history-rewrite-baseline/` was read on 2026-12-01 and
  holds neither `v11.0.0` nor the commits since.

## Goals / Non-Goals

**Goals:**

- 11.0.0 is released without waiting for a landing this repository does not own.
- Each fact has one owner: DR-0008 the decision and its reason, the release steps the order a
  maintainer follows, the Changelog the record of the change.
- Every sentence the change makes untrue is corrected, the earlier `Unreleased` entry and the text
  of `cut-release-11-0-0` included.

**Non-Goals:**

- Running, dating or scoping the rewrite, or changing its executor, its transformation or the
  requirement's text.
- Changing any release step, check or gate.
- Preparing a second edition before the rewrite. The tag set is open-ended, so one could ship, but
  nothing here prepares it.

## Decisions

- **A new record updates DR-0006; DR-0006 is neither rewritten nor superseded.** DR-0006's ruling,
  its alternatives and its boundary all still govern, and DR-0008 adds an order and the tag it
  brings into the rewrite. Alternative considered: rewriting DR-0006 in place; the record form
  forbids it. Alternative considered: superseding DR-0006; a superseding record must restate what
  it keeps, and here that is almost all of DR-0006.
- **The tag set follows DR-0006's definition, not a count.** DR-0006 defines the rewrite by its
  oldest replaced commit, so every release tag on a later commit is in it: sixteen when the
  department head decided, seventeen once `v11.0.0` is tagged. Writing a number would be wrong the
  moment another edition shipped first; the Change that checks the rewrite derives the set from Git
  at the run's head.
- **The release steps carry the order, and DR-0008 the reason.** The Changelog records both, as it
  records every change; no other place states the order. `11.0.0` is named in the record, not in
  the steps, where a value that every edition changes would go stale.
- **The map is due before the first edition released after the rewrite, not before 11.0.0.** The
  scenario sits under the rewrite's requirement and applies once the rewrite has been published.
  The earlier sentence in the release steps was stricter than the scenario, and this Change aligns
  it.
- **The Change `cut-release-11-0-0` changes in place.** It is active and only its precondition
  moved; a second Change restating its tasks would give them two owners.

## Risks / Trade-offs

- [11.0.0's tree cites commits the rewrite replaces, so `v11.0.0` keeps those citations once it is
  recreated] → DR-0008 states it. They resolve through the map, the files DR-0005 links stay
  readable at the recreated `v10.3.0`, whose tree is unchanged, and correcting the live citations
  on `dev` stays with the Change that follows the rewrite.
- [The rewrite recreates `v11.0.0` and its Release, which DR-0006 did not count] → the
  requirement's scenario "The decided rewrite reaches a peer" already covers recreating any tag and
  Release with its original name, message and notes.
- [ETHOS plans the rewrite from the sixteen tags that the scope approved on 2026-12-05 named] → the maintainer who lands this Change tells the ETHOS product session once DR-0008 is on
  `dev`, naming the record and the added tag.
- [The 2026-12-01 baseline lacks `v11.0.0` and its Release] → the Change that checks the rewrite
  reads Git and both Forges again at the run's head; the Release's notes are the edition's
  Changelog section, which Git keeps.
- [ETHOS never builds its second landing] → the exception stays unused; nothing here depends on it.

## Migration Plan

Land this Change on `dev` and publish it to both peers, then run the steps of
`cut-release-11-0-0` from task 3.1. When ETHOS's second landing ships, the rewrite reads DR-0006 as
DR-0008 updates it.
