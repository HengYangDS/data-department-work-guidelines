## Why

Since 11.0.0 on 2026-12-11, `dev` has taken eight archived Changes, and `Unreleased` in
[the Changelog](../../../../CHANGELOG.md) holds one Added, nine Changed and two Fixed entries. They
add or change:

- the width rule of step 4 in [making a change](../../../../CONTRIBUTING.md#make-a-change);
- the repository's ignore and attributes files, its licence, the locked ETHOS release and supply,
  its CI Mise version, and the OpenSpec rule that places the full proof;
- the link to the decision-record form, the README edition example, and two release-procedure
  steps.

No entry removes or narrows a normative duty, a stable member or Agent route, or a contributor
command — the public surface [publication](../../../specs/publication/spec.md) defines — and no
entry is an incompatible change. The publication requirement "Versions follow the compatibility of
the public surface" takes a minor increment for compatible additions, so the next edition is
11.1.0.

## What Changes

- `VERSION` moves from 11.0.0 to 11.1.0, and the prepared source lands on `dev`.
- `Unreleased` stays as it is until the cut. Steps 3 to 5 of
  [publishing a release](../../../../CONTRIBUTING.md#publish-a-release) move it under a dated
  heading, sign the tag, create the Release on each peer and check the links.
- No specification, topic, check or contributor command changes for this release.

Out of scope: the one rewrite of published history that DR-0006 records and DR-0008 places after
the edition; it stays for its own Change.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `openspec/specs` was searched for version, release, publication and edition. The publication
requirements govern the edition this Change prepares and change none of their text, so
`.openspec.yaml` sets `skip_specs: true`.

## Duties

No duty of members or Agents doing the department's work changes. Setting the edition's number
binds no one who reads or cites the guidelines. The rules on the same act are
[guideline stewardship](../../../../docs/charter.md#guideline-stewardship), which says what
`VERSION` names, and the
[fourth non-negotiable boundary](../../../../docs/charter.md#four-non-negotiable-boundaries), on
claimed completion; both are unchanged, and no topic's wording changes.

## Impact

- `VERSION` and the Change's OpenSpec artifacts.
- Both Forges receive the edition through the steps in
  [Contributing](../../../../CONTRIBUTING.md); source jobs, the signed tag and the Release are
  observed per peer, and neither peer's evidence substitutes for the other's.
