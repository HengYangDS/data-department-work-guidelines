## Why

A read-only review lens on 2027-01-02 reported three wording defects in the maintainer guides
after 11.6.0: the land guide adds `--peer PEER` to the retire apply command, which that command
refuses because the receipt fixes the peer choice; the release guide uses `TREE_URL` without a
definition in the identifiers list the guides index owns; and the observation states list
`no_run` as if it were an open state like `unknown`.

## What Changes

- [the land guide](../../../../docs/guides/land-and-publish.md) states that `--peer PEER` goes on the
  preview, naming a peer that can be read; the receipt fixes the choice and the apply command has
  no `--peer`. It also states that `no_run` blocks the observation (gap `hosted_run_missing`),
  and that `unknown` is the open state read again.
- [the guides index](../../../../docs/guides/README.md) defines `TREE_URL` in its identifiers list.
- [the Changelog](../../../../CHANGELOG.md) gains one `Unreleased` entry.
- No specification, check or contributor command changes.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. The edits correct guide wording, so `.openspec.yaml` sets `skip_specs: true`.

## Work duties

None.

## Impact

- `docs/guides/land-and-publish.md`, `docs/guides/README.md` and `CHANGELOG.md`.
