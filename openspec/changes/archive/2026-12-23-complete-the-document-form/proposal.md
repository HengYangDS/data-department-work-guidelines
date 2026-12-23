## Why

Three things under `docs/` depart from the document form that installed ETHOS 0.2.0 publishes
(`docs/governance/docs-registry.md` at `v0.2.0`):

- **Two removed records have not returned.** The form says that no record is ever removed, and
  that one removed earlier comes back once the engine reads the four statuses. The index says the
  same of DR-0002 and DR-0003: each "returns with the engine that reads its status". ETHOS reads
  the four statuses since 0.2.0-beta.16 (its Changelog entry of 2026-12-17), which this repository
  locked on the same day in `26426dae`.
- **One number names two records.** `f4242fb5` (2026-09-25) rewrote DR-0004, the ETHOS adoption
  decision of 2026-07-12, with a new title, date and ruling under the same number. Its Change meant
  to amend one decision; the form makes a changed ruling a new record. The index does not mention
  the earlier one.
- **Thirteen pages carry a retired relation.** Their front matter declares
  `relations.canonical_for`, which ETHOS retired in 0.2.0-beta.15 (2026-12-13) and stops accepting
  after 0.2.0.

None of these was unknown. `migrate-decision-records` (2026-12-01) left the first two to later work,
and no Change took them up. The moves to 0.2.0-beta.16, beta.17, beta.18 and 0.2.0 each recorded the
third, as ten and then thirteen `repository_paradigm_document_relation_departed` gaps, and left it.
The paradigm reports only the third: it accepts any index row for a number without a file.

## What Changes

- Return three records to `docs/decisions/` as they last were, each with the form's front matter,
  `restored_from`, and the banner that says it no longer governs:
  - DR-0002, Reader Entries and the Former Monolith: deprecated on 2026-09-25.
  - DR-0003, 本地采用准备 (Local Rollout Readiness): deprecated on 2026-09-25.
  - DR-0011, ETHOS adopter 接入 (ETHOS Adoption), the DR-0004 of 2026-07-12: superseded by DR-0004
    on 2026-09-25. DR-0004 gains `supersedes: DR-0011`; its text does not change. DR-0010 cites two
    lines of DR-0004 by number and now names the commit where they have those numbers.
- Give the three records linked rows in the index, in place of the two rows that said "removed".
- Remove `canonical_for` from the thirteen pages, leaving `relations: {}`: the charter, the seven
  other topics, the three indexes (`docs/README.md`, `docs/decisions/README.md` and
  `docs/guides/README.md`) and the two guides.
- Write DR-0006's `updated_by` as the block list that DR-0010 and ETHOS's own records use.
- Make Check in `CONTRIBUTING.md` ask a Change that moves the locked ETHOS release to repair each
  gap that the repository paradigm reports, required or not, or to name who repairs it and when.
- Record the change under `Unreleased` in `CHANGELOG.md`.

No ruling in force changes, and no topic's text changes.

**BREAKING**: none.

Out of scope: any change to what a record decided; the report ETHOS does not make for a record that
is due to return, which belongs to ETHOS; the re-anchor of the rebuild record
`remove-generated-line-from-history`, which the next Change makes; publication and the Lane's
retirement, which follow the landing as workflow.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None (`skip_specs`). `openspec/specs` (guidance-discovery, publication, verification) was searched
for front matter, relations, `canonical_for`, decision records, DR numbers and the locked release.
guidance-discovery says that decision records may not own a work duty, and publication says that a
later rewrite needs its own record; the returned records keep both. No requirement is contradicted
or narrowed.

## Duties

None is added, altered or removed. The acts are repairing front matter, returning records and moving
the locked ETHOS release. Two sections of `CONTRIBUTING.md` hold every rule on them: Make a change,
whose step 4 covers a page's front matter, historical text and citing a file no longer in the tree;
and Check, which this Change extends. The charter and the topics hold none (searched for front
matter, relations, decision record and ETHOS). These rules bind the repository's maintainer, not
members or Agents doing Data Department work.

## Impact

- `docs/decisions/`: three returned records, the index, the front matter of DR-0004 and
  DR-0006, and one phrase of DR-0010.
- The front matter of the thirteen pages, `CONTRIBUTING.md` and `CHANGELOG.md`.
- Compatibility: no work duty, route or command changes. This is a compatible change.
