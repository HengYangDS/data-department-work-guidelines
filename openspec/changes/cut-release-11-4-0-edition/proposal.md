## Why

Step 3 of [publishing a release](../../../../docs/guides/publish-a-release.md#publish-a-release) moves
`Unreleased` in [the Changelog](../../../../CHANGELOG.md) under a dated heading with the actual date
and commit. Change `cut-release-11-4-0` set `VERSION` to 11.4.0 and archived with the notes still
under `Unreleased`; an archived Change cannot be edited, so the cut needs its own Change.

## What Changes

- [the Changelog](../../../../CHANGELOG.md) gains the heading `## [11.4.0] - 2026-12-30` between
  `## [Unreleased]` and `### Changed`. The notes stay where they are, under that heading.
- No specification, topic, check or contributor command changes.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. The cut is a Changelog edit that changes no requirement, so `.openspec.yaml` sets
`skip_specs: true`.

## Work duties

None.

## Impact

- `CHANGELOG.md` only. The edition reaches both Forges through the steps in
  [publishing a release](../../../../docs/guides/publish-a-release.md).
