# Proposal: repair-two-stale-pointers

## Why

A whole-repository audit on 2026-12-16 found two pointers in the guidance that no longer lead
a reader anywhere:

1. `docs/decisions/README.md` names the record form as installed ETHOS's
   `docs/governance/docs-registry.md`, section "Decision records", by a bare path. A reader who
   has only this repository cannot reach it, and no check here reads it: the path is not a link,
   so neither `mise run check` nor a release's `external-links` gate sees whether it still exists.
2. `README.md` shows `v10.3.0` as its example of an exact edition, while `v11.0.0` is the current
   signed release tag (`git tag --list 'v1*'` on 2026-12-16; `VERSION` holds `11.0.0`).

## What Changes

- `docs/decisions/README.md` links the record form to the ETHOS release this repository locks, so
  a reader with only this repository reaches it and the release's live link check covers it.
- `README.md` shows `v11.0.0` as its example of an exact edition.
- `CHANGELOG.md` records both under `Unreleased`.
- No other tracked file changes.

## Capabilities

### New Capabilities

None. No specification is introduced (`skip_specs: true`).

### Modified Capabilities

None. `openspec/specs` was searched in full on 2026-12-16: `guidance-discovery` (six
requirements), `publication` (four) and `verification` (two) hold the repository's stored
requirements, and neither edit contradicts or narrows one. `publication`'s "Citations name a
signed release tag" asks the public entry to name the edition's signed release tag rather than a
commit or a branch; both the current example and its replacement are signed release tags, and the
requirement sets the rule, not the example that shows it.

## Work duties

None. No rule on the same act changes: this Change moves where a pointer leads and refreshes an
example, and leaves every duty of members and Agents as it stands.

## Impact

A reader of the decisions index now needs the network to open the record form, and a reader of the
public entry sees the current edition as its example. Both files are documentation.
