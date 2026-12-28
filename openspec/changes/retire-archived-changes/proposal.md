## Why

The repository owner asked on 2026-12-28 to delete the Changes already archived under
`openspec/changes/archive/`. At `893096cd` they are 79 Changes, 334 tracked files and 856,394
bytes, dated 2026-12-01 to 2026-12-28. Git keeps every byte in its history. The three
specifications state no requirement that keeps them, and the earlier Change
`retire-archives-before-december` (`58af85f8`) retired the 81 archives from before December the same
way.

## What Changes

- Remove the 79 archived Changes from `openspec/changes/archive/` (334 tracked files).
- Add a `Removed` entry under `Unreleased` in `CHANGELOG.md` recording the removal.
- Keep the decision records and Changelog lines that cite an archived path at a full commit or as
  history; none links into the current archive tree.

**BREAKING**: none. No requirement, gate or profile section changes.

Out of scope: a retention rule for later archives; the archive copy this Change itself leaves when
it is archived.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. Searched `openspec/specs` for archive and retention: no requirement mentions archived
Changes, so `.openspec.yaml` sets `skip_specs: true`.

## Impact

`openspec/changes/archive/` (334 files removed) and `CHANGELOG.md`. Git history keeps every byte,
and every current citation of an archived path names a full commit.
