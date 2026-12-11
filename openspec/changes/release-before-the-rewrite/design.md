## Context

See [proposal.md](proposal.md) — Why. The constraints that shape the approach:

- The record form fixes a record at acceptance and gives `updates` and `updated_by` for a part
  another record changes (installed ETHOS's `docs-registry.md`, "The life of a record"), so
  DR-0006 is not rewritten and not superseded.
- The publication requirement "Published history changes only by the recorded decision" allows
  "the one rewrite DR-0006 records" and makes the map due before the next edition is released.
  Its scenario "The decided rewrite reaches a peer" already says each recreated tag keeps its name
  and message and each Release carries its original notes.
- The Change `cut-release-11-0-0` is active on `dev` at `3049e147` and its task 3.1 waits for the
  rewrite.
- The pre-rewrite baseline is kept in `build/evidence/history-rewrite-baseline/`, read on
  2026-12-01.

## Goals / Non-Goals

**Goals:**

- 11.0.0 is released without waiting for a landing this repository does not own.
- The rewrite still covers every release tag published before it, `v11.0.0` included.
- Each fact has one owner: the record states the scope and reason, the release steps state the
  order, and the Changelog points at them.
- Every sentence the change makes untrue is corrected, the earlier `Unreleased` entry included.

**Non-Goals:**

- Running, dating or ordering the rewrite. ETHOS carries it out; this Change only places the
  edition before it.
- Changing the rewrite's executor, its transformation, or the requirement's text.
- Changing any release step, any check or gate.
- A second edition before the rewrite. The tag set is a range, so one could ship, but nothing here
  prepares it.

## Decisions

- **A new record updates DR-0006; the accepted record is not rewritten.** The form fixes a record
  at acceptance, and DR-0006's ruling stands apart from the tag count. Alternative considered:
  rewriting DR-0006 in place; rejected, because the form forbids it. Alternative considered:
  superseding DR-0006; rejected, because most of it still governs and a superseding record must
  restate what it keeps, copying the rewrite's whole condition set.
- **The tag set is a range that ends at the run, not a fixed count.** "Every release tag from
  `v8.0.0` to the last edition released before the rewrite", sixteen tags at the decision and
  seventeen once `v11.0.0` is tagged. A fixed number would be wrong the moment another edition
  shipped first, and the requirement speaks of every published tag; the Change that checks the
  rewrite derives the set from Git at its head.
- **The order is stated once, in the release steps, and the reason once, in DR-0008.** A
  maintainer reads the steps; a reader asking why reads the record. `11.0.0` is named in the
  record, not in the steps, where a value that every edition changes would go stale.
- **The map is due before the first edition released after the rewrite, not before 11.0.0.** The
  scenario sits under the rewrite's requirement and speaks of the edition that follows it; 11.0.0
  cites no replaced commit and precedes it.
- **The Change `cut-release-11-0-0` changes in place.** It is active and only its precondition
  moved; a second Change restating its tasks would duplicate them (DR-0005).
- **The Changelog states the tag scope by pointing at the record.** One owner, and no count to
  correct again when the set moves.

## Risks / Trade-offs

- [The rewrite recreates one more tag and Release than DR-0006 named at acceptance] → DR-0008
  records it before the first tag moves, and the requirement's scenario already covers recreating
  a tag and a Release with their original names, messages and notes.
- [A reader pins `v11.0.0`'s commit by id, and the rewrite replaces it] → the map translates it;
  the requirement already tells readers that a clone made before the rewrite must be reset.
- [ETHOS never builds its rebuild landing] → the exception stays unused. Nothing here depends on
  the rewrite happening.
- [Another edition ships before the rewrite] → the range's end moves with it, and DR-0008's
  decision covers every tag published before the rewrite rather than a list.

## Migration Plan

Land this Change on `dev` and publish it to both peers, then run the steps of
`cut-release-11-0-0` from task 3.1. When ETHOS ships its rebuild landing, the rewrite reads
DR-0006 as DR-0008 updates it, and the Change that checks the rewrite derives the tag set from Git
at the run's head.
