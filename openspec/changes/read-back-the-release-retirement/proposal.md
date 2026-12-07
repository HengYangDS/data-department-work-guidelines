## Why

The release procedure ends with "retire only the landed Work Lane and temporary refs through ETHOS"
(`CONTRIBUTING.md:171-172`). Nothing reads that retirement back: the observation before it covers
the peer's refs, Release and jobs at the tag, not what remains after the refs are removed. A survey
of every step in `CONTRIBUTING.md` on 2026-12-07 found this the only step whose end state no gate and
no read checks, and it is the same shape as the omission that left three proposal refs on the Forges
for two days: the text states the act and not the state that act should leave.

## What Changes

- Add one clause to step 5 of "Publish a release": after the retirement, read
  `git ls-remote --heads PEER` and `git ls-remote --tags PEER` and confirm the peer carries only the
  accepted and release branches and the edition's tags. The gate list stays as it is.
- Record the addition in `CHANGELOG.md` under Changed.

## Capabilities

### New Capabilities

None. The Change adds no capability: it states how an existing requirement of the publication spec
is met, in the guide that already carries the release steps.

### Modified Capabilities

None. The search covered `openspec/specs/publication/spec.md` and
`openspec/specs/verification/spec.md` for every requirement on publication, temporary refs and
retirement, and `openspec/specs/guidance-discovery/spec.md` for what the guide may state. Requiring
a maintainer to read the peer's refs after removing temporary ones adds no requirement to any of
them and narrows none. `.openspec.yaml` sets `skip_specs`, and the Changelog says so.

## Work duties

No duty changes.

## Impact

- `CONTRIBUTING.md` step 5 gains the read-back; `CHANGELOG.md` records it. No code, no dependency and
  no ETHOS change.
