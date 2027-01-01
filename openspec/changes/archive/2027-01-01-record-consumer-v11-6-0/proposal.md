## Why

The consumer register [the consumers register](../../../../docs/reference/consumers.md) records one row's
last observed pin, and the architecture-publications session reported on 2027-01-01 that it moved
its pin to `v11.6.0` in its own commit `e14bb655`. The row still says `v11.5.0`, 2026-12-31 reply.

## What Changes

- [the consumers register](../../../../docs/reference/consumers.md) records `v11.6.0`, 2027-01-01 reply
  for `architecture-publications`.
- [the Changelog](../../../../CHANGELOG.md) gains one `Unreleased` entry naming the Change.
- No specification, topic, check or contributor command changes.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. The edit records an observed fact in the consumer register, so `.openspec.yaml` sets
`skip_specs: true`.

## Work duties

None.

## Impact

- `docs/reference/consumers.md` and `CHANGELOG.md` only.
