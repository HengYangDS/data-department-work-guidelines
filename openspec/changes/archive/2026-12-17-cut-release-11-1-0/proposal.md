## Why

Since the 11.0.0 release Change's archive (`1e2aa4e7`), `dev` has taken ten archived Changes:
`git log --diff-filter=A --name-only 1e2aa4e7..1d754908 --
'openspec/changes/archive/*/proposal.md'` lists ten. `Unreleased` in
[the Changelog](../../../../CHANGELOG.md) holds one Added, nine Changed and two Fixed entries. They
add or change:

- the width rule of step 4 in [making a change](../../../../CONTRIBUTING.md#make-a-change);
- the repository's ignore and attributes files, its licence, the locked ETHOS release and supply,
  its CI Mise version, and the OpenSpec rule that places the full proof;
- the link to the decision-record form, the README edition example, and two release-procedure
  steps.

No entry removes or narrows a normative duty, a stable member or Agent route, or a contributor
command — the public surface
[publication](../../../specs/publication/spec.md) defines — and no entry is an
incompatible change. The publication requirement "Versions follow the
compatibility of the public surface" takes a minor increment for compatible additions, so the next
edition is 11.1.0.

## What Changes

- `VERSION` moves from 11.0.0 to 11.1.0, and the prepared source lands on `dev`.
- `Unreleased` stays as it is until the cut. Steps 3 to 5 of
  [publishing a release](../../../../CONTRIBUTING.md#publish-a-release) move it under a dated heading,
  sign the tag, create the Release on each peer and check the links; those steps wait for the
  department head's word before the `main` push, the tag and the Release.
- No specification, topic, check or contributor command changes for this release.

Out of scope: the one rewrite of published history that DR-0006 records, which has not run and
that ETHOS carries out under its own governance; DR-0008 places it after 11.0.0 and covers any
later edition released before it runs.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `openspec/specs` was searched for version, release, publication and edition. The publication
requirements govern the edition this Change prepares and change none of their text, so
`.openspec.yaml` sets `skip_specs: true`.

## Duties

No duty of members or Agents doing the department's work changes. Publishing an edition is a
maintainer act, and these are all the rules on it in the charter and the topics, found by searching
both for tag, release, edition, publish and publication:
[guideline stewardship](../../../../docs/charter.md#guideline-stewardship), on what `VERSION` names
and on using the signed tag for exact released content; the
[fourth non-negotiable boundary](../../../../docs/charter.md#four-non-negotiable-boundaries), on
claimed completion; and, in [delivery](../../../../docs/deliver.md),
[naming the state](../../../../docs/deliver.md#name-the-state-not-the-effort), whose "Published"
state may not be inferred from verification, and
[evidence setting the limit of the claim](../../../../docs/deliver.md#evidence-sets-the-limit-of-the-claim),
whose rows say a merged change is not yet published and a published revision not yet in effect. The
other matches govern other acts, for example data production releases in
[data](../../../../docs/data.md), release readiness and the release of a blocked state in
[decisions](../../../../docs/decide.md), and, in [growth](../../../../docs/grow.md), a rule on delegations
that applies from the first period after the edition that publishes it. None changes; the tag stays
signed and each Forge's release still needs its own evidence.

## Impact

- `VERSION` and the Change's OpenSpec artifacts.
- Both Forges receive the edition through the steps in
  [Contributing](../../../../CONTRIBUTING.md); source jobs, the signed tag and the Release are
  observed per peer, and neither peer's evidence substitutes for the other's.
