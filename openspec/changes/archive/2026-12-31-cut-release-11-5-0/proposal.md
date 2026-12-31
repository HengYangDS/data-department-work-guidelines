## Why

The department head asked on 2026-12-31 to publish edition 11.5.0. `Unreleased` holds the two
Changes since 11.4.0: `close-procedure-gaps` (the release guide's GitHub push precondition, the
pre-archive relative link depth, and the retry on an unreadable Forge answer) and
`state-release-cadence` (the on-demand release cadence and the refreshed consumer and request
registers).

## What Changes

- Set `VERSION` to `11.5.0`; the notes stay under `Unreleased` until the edition Change cuts them
  to a dated section.
- SemVer: both Changes are procedure and register edits with no incompatible change to the
  public surface, so the minor number fits.
- No specification changes beyond the two Changes (`skip_specs: true`).

**BREAKING**: none.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None (`skip_specs: true`).

## Work duties

None; the two Changes keep their own statements.

## Impact

`VERSION`.
