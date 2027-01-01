## Why

When one Forge cannot be reached, the land guide's retire step still reads as one operation
over every peer: a preview that cannot read a peer answers `observation_unknown` and nothing
is retired, so the peer that answered keeps its proposal ref until the other Forge is back.
ETHOS takes `--peer PEER` on both publish and retire, and the publication requirement already
says an unavailable unselected Forge does not block the selected one for an edition. The
guide does not say that a proposal ref can be retired on one peer alone.

## What Changes

- `docs/guides/land-and-publish.md` Retire the proposal ref section states that `--peer PEER`
  retires that peer alone, so a peer that cannot be read holds only its own retirement and
  its own delivery.
- `CHANGELOG.md` records it under `Unreleased`.

No specification changes.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None (`skip_specs: true`). The publication requirement already states that an unavailable
unselected Forge does not block the selected one; this Change only brings the procedure
sentence in line with it.

## Work duties

None; this is a maintainer procedure for this repository, not a duty of members and Agents
in the guidelines topics.

## Impact

`docs/guides/land-and-publish.md`, `CHANGELOG.md`.
