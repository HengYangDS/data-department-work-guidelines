## Why

Step 3 of [publishing a release](../../../../CONTRIBUTING.md#publish-a-release) moves `Unreleased`
in [the Changelog](../../../../CHANGELOG.md) under a dated heading with the actual date and commit.
The department head released 11.1.0 on 2026-12-17 (「现在发」, in
`build/evidence/owner-words.md` O3), after Change `cut-release-11-1-0` had set `VERSION` to 11.1.0
and archived with the notes still under `Unreleased`; an archived Change cannot be edited, so the
cut needs its own Change.

## What Changes

- [the Changelog](../../../../CHANGELOG.md) gains the heading `## [11.1.0] - 2026-12-17` between
  `## [Unreleased]` and `### Added`, as `docs: cut 11.0.0` (`0ca79943`) did for 11.0.0. The notes
  stay where they are, under that heading.
- No specification, topic, check or contributor command changes.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `openspec/specs` was searched for version, release, publication and edition; the cut is a
Changelog edit that changes no requirement, so `.openspec.yaml` sets `skip_specs: true`.

## Duties

No duty of members or Agents doing the department's work changes. The cut is a maintainer act of
publishing an edition, and the rules on it are those `cut-release-11-1-0` named:
[guideline stewardship](../../../../docs/charter.md#guideline-stewardship),
[four non-negotiable boundaries](../../../../docs/charter.md#four-non-negotiable-boundaries),
[naming the state](../../../../docs/deliver.md#name-the-state-not-the-effort) and
[evidence setting the limit of the
claim](../../../../docs/deliver.md#evidence-sets-the-limit-of-the-claim). None changes.

## Impact

- `CHANGELOG.md` only. The edition reaches both Forges through the steps in
  [Contributing](../../../../CONTRIBUTING.md).
