## Why

The publication requirement "Published history changes only by the recorded decision" in
`openspec/specs/publication/spec.md` carries the mechanics of the one history rewrite: nine
scenarios and 113 lines on the message, trees, tags, new projects and pins of that rewrite. The
five decision records already state what it may change; every amendment edited both the records
and the requirement.

The architecture review and whole-repository audit of 2026-12-28 found four more places where one
statement lives twice or points at an old version: the charter's "From Principle to Action"
repeats the task map's topic inventory; the "Prove and land" section of CONTRIBUTING embeds the landing
procedure beside the two guides in `docs/guides/`; the decision index links the decision-record
form at ETHOS v0.2.0 while the repository pins 0.3.0-beta.3; and an `Unreleased` Changelog
sentence still says Chinese stays in the archived OpenSpec Changes that the same section's
`Removed` entry says left the tree. The repository owner asked on 2026-12-28 to apply the
review's recommendations in full.

## What Changes

- Replace "Published history changes only by the recorded decision" with the shorter requirement
  "Published history changes only by a recorded exception" (REMOVED and ADDED): the general
  promise, the two Forges' signed graph and protections, and three general scenarios stay; six
  rewrite mechanics scenarios leave the requirement, and "The rewrite would change more than the
  line" becomes the short scenario "A change goes beyond the recorded exception". The requirement
  names the decision records that hold the rewrite's conditions. The scenario "A tag is recreated
  in the decided rewrite" of "An edition is released on a Forge by that Forge's own evidence"
  names the new requirement, and the guide and `SECURITY.md` do too.
- Add DR-0014, which records the owner's choice that the requirement is replaced under the new
  name and that the one rewrite's conditions live in the decision records; update DR-0006 with its
  `updated_by` entry and the mark "(Replaced by DR-0014)"; list DR-0014 in the decision index.
- Shorten the charter's "From Principle to Action" to the three-layer shape and a route to the
  task map, which owns the topic inventory.
- Move the landing procedure from "Prove and land" in CONTRIBUTING to the new guide
  `docs/guides/land-and-publish.md`. CONTRIBUTING keeps the section, its anchor and two
  invariants: never push around a refusal, and count a Forge delivered only after its own run at
  the head has ended. The guides index lists the guide.
- Update the decision-record form link in `docs/decisions/README.md` from ETHOS v0.2.0 to
  v0.3.0-beta.3.
- Fix the `Unreleased` translation entry that names the archived OpenSpec Changes, and record this
  Change under `Unreleased` in `CHANGELOG.md`.

**BREAKING**: none.

Out of scope: changing what any decision record allows the rewrite to change; any topic's rule;
the archived Changes, which stay only in Git history.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `publication`: "Published history changes only by the recorded decision" in
  `openspec/specs/publication/spec.md` is replaced by "Published history changes only by a
  recorded exception", shorter; the one-off rewrite mechanics leave the requirement for the
  decision records that state them, and the requirement "An edition is released on a Forge by
  that Forge's own evidence" names the new requirement.

## Work duties

None. No duty of a member or an Agent changes. Searched `docs/` for the statements this Change
touches — the topic inventory, the landing procedure and the decision-record form — and no topic
states a duty about them. The rules on the same acts are [guideline
stewardship](../../../../docs/charter.md#guideline-stewardship) and [making a
change](../../../../CONTRIBUTING.md#make-a-change); both stay as they are and this Change obeys them.

## Impact

`openspec/changes/trim-duplicated-guidance/specs/publication/spec.md` (the delta merged into
`openspec/specs/publication/spec.md` at archive), `docs/decisions/` (new DR-0014, its index row,
DR-0006's mark), `docs/charter.md`, `CONTRIBUTING.md`, `docs/guides/` (new guide and its index,
the renamed requirement), `SECURITY.md`, `docs/decisions/README.md` and `CHANGELOG.md`.
