## Why

Since 10.3.0 on 2026-11-30, `dev` has taken 47 archived Changes, 45 of which remain in
`openspec/changes/archive/`. Several of them change, in an incompatible way, what this repository
promises its readers, the projects that cite it, and its maintainers:

- The work score and the measuring rules leave
  [Grades, tiers, and growth](../../../../docs/grow.md): the five-level score for one piece of work,
  how a period is read with its two further conditions for D, the evidence for a tier, and the
  procedure of assessing fairly. The `Removed` section of
  [the Changelog](../../../../CHANGELOG.md) records this as the department head's decision of
  2026-12-02.
- The work-practice specification leaves, and with it two duties that only a specification stated
  (the same section, fourth entry).
- The `quality` and `repository-governance` specifications and, in all, 27 requirements across
  five specifications leave (second entry), and the four governance pages with the two OpenSpec
  indexes do as well, their procedures moving into
  [Contributing](../../../../CONTRIBUTING.md) (fifth entry).

The public surface is normative duties, stable member and Agent routes, and contributor commands
([publication](../../../specs/publication/spec.md)). Removing duties, and the routes
readers reached them by, is incompatible rather than additive, so the next edition takes a major
increment.

## What Changes

- **BREAKING** for a reader who assessed tiers by the removed procedure, and for any link to the
  grow page's removed anchors.
- `VERSION` moves from 10.3.0 to 11.0.0, and the prepared source lands on `dev`.
- `Unreleased` stays as it is until the cut. Steps 3 to 5 of
  [publishing a release](../../../../CONTRIBUTING.md#publish-a-release) move it under a dated
  heading, sign the tag, create the Release on each peer and check the links.
- No specification, topic, check or contributor command changes for this release.

Out of scope: the one rewrite of published history that DR-0006 records and that
[DR-0008](../../../../docs/decisions/dr-0008-release-before-the-rewrite.md) now places after this
edition.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `openspec/specs` was searched for version, release, publication and edition. The
publication requirements govern the edition this Change prepares and change none of their text,
so `.openspec.yaml` sets `skip_specs: true`.

## Duties

No duty of members or Agents doing the department's work changes. Setting the edition's number
binds no one who reads or cites the guidelines. The rules on the same act are
[guideline stewardship](../../../../docs/charter.md#guideline-stewardship), which says what `VERSION`
names, and the
[fourth non-negotiable boundary](../../../../docs/charter.md#four-non-negotiable-boundaries), on
claimed completion; both are unchanged, and no topic's wording changes.

## Impact

- DR-0006's rewrite follows this edition, as
  [DR-0008](../../../../docs/decisions/dr-0008-release-before-the-rewrite.md) records. The scenario
  "A replaced commit is cited", under the requirement "Published history changes only by the
  recorded decision" in the
  [publication specification](../../../specs/publication/spec.md), says that before the
  next edition is released, the accepted branch tracks a map from each replaced commit to its
  counterpart; the first edition after the rewrite owes it, not this one.
- The Change stays active on `dev` from its landing until its last task has its evidence.
- Both Forges receive the edition through the steps in
  [Contributing](../../../../CONTRIBUTING.md); source jobs, the signed tag and the Release are
  observed per peer, and neither peer's evidence substitutes for the other's.
