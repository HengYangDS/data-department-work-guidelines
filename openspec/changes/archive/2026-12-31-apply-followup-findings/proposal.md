## Why

Four follow-ups from the 2026-12-31 diagnosis are still open and each is local to this
repository's own procedure pages. The ETHOS release step in `CONTRIBUTING.md` does not read
`ethos status --json` before a pin move, so a new release's paradigm requirement is found
late. Two interim holds state their exit condition only in a comment on the file that carries
the hold, so the [request register](../../../../docs/reference/ethos-requests.md) does not show
them. The how-to guides number their steps and cite another guide's step number, so an
inserted step silently breaks a reference. And the land guide does not say how long
`build/evidence/` is kept.

## What Changes

- `CONTRIBUTING.md` adds one bullet to the ETHOS release step: run `ethos status --json` on
  the lane and record in the Change the paradigm gaps it names. The step counts four things.
- `docs/reference/ethos-requests.md` gains an `Interim holds without a request` table with two
  rows, the spelling increment in `.config/checks/vale/vale.ini` and the `skills` gate listed
  in both proof sets of `system/gates.toml`, each with its exit and when it is checked. Those
  two files point to the table instead of restating the exit, and `CONTRIBUTING.md` points to
  it for both holds.
- `docs/guides/land-and-publish.md`, `docs/guides/admit-a-runner.md` and
  `docs/guides/retire-superseded-downloads.md` state each step as a `##` section, and
  `docs/guides/publish-a-release.md` links to the land guide's sections by anchor instead of
  step number.
- `docs/guides/land-and-publish.md` states the evidence line: evidence stays while its Change
  is the current evidence owner, and the Change's tracked record keeps what a later maintainer
  needs beyond that.
- `CHANGELOG.md` records all of it under `Unreleased`.

No specification changes.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None (`skip_specs: true`).

## Work duties

None; these pages state how a maintainer works on this repository, not a duty of members and
Agents in the guidelines topics.

## Impact

`CONTRIBUTING.md`, `docs/reference/ethos-requests.md`, `.config/checks/vale/vale.ini`,
`system/gates.toml`, the four guides named above, and `CHANGELOG.md`.
