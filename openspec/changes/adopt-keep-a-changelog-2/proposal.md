# Proposal

## Why

The Changelog says it follows Keep a Changelog 1.1.0 (`CHANGELOG.md` at `4c3676ef`). The shared
version policy prefers the latest stable release of a format a repository declares it follows, and
names Keep a Changelog. The page `https://keepachangelog.com/en/2.0.0/` exists, and its own
changelog dates 2.0.0 to 2026-06-07 and says it "breaks the guidance, not the format": the six
change types, the dates, and the `Unreleased` and `[YANKED]` markers are unchanged. Its version
switcher does not list 2.0.0 yet, and the upstream repository's newest tag is `v1.1.2` (read
17:21:31). The `ETHOS 仓库纳管` session asked on 2026-12-02 that this repository move to 2.0.0,
relaying the department head's decision to adopt it early.

## What Changes

- The Changelog's preamble names Keep a Changelog 2.0.0 and links its page.
- An `Unreleased` entry records the move.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. No specification, gate or test outside archived Changes names a Keep a
Changelog version (`rg` over the lane, read 17:23).

## Duties

- **Altered:** none; the entries keep the same format.

## Impact

- `CHANGELOG.md` only.
- The `ETHOS 仓库纳管` session is told the commit after landing.
