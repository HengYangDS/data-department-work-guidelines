## Why

The department head asked four items be settled the way the agent judges best for the final
state. Three concern the release record: the release cadence was only a habit (an edition after
every batch, two Changes each), the consumer register still carries a project that does not cite
a release tag and an observation older than the 11.4.0 notices, and the ETHOS request register
still shows two requests as not sent after they were sent and answered on 2026-12-31.

## What Changes

- `docs/guides/publish-a-release.md` states the cadence: cut an edition when the department head
  asks for one or when a project citing the guides needs a change that only a signed release
  tag can carry; Changes land on `dev` between editions.
- `docs/reference/consumers.md` records `architecture-publications` at `v11.4.0` (project
  readback, 2026-12-31) and removes the `ddwg-film` row, because its session reported that it
  pins a commit and per-file hashes in its own manifest rather than a release tag, which the
  page's own rule excludes; a sentence below the table keeps that fact.
- `docs/reference/ethos-requests.md` records Requests 23 (the CI model's `jdx/mise-action` pin
  to v5.8.0) and 24 (`normative_sources` compared with `role: policy` pages) as sent and
  answered on 2026-12-31, with their exits.
- `CHANGELOG.md` records all four under `Unreleased`.

No specification changes.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None (`skip_specs: true`).

## Work duties

None; the guide states when a maintainer cuts an edition, and the two reference pages record
observations.

## Impact

`docs/guides/publish-a-release.md`, `docs/reference/consumers.md`,
`docs/reference/ethos-requests.md`, `CHANGELOG.md`.
