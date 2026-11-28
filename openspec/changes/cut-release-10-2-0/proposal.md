## Why

The Change `hire-for-qualities-and-tell-tiers`, landed on `dev` on 2026-11-28, adds two rules: hiring
may weigh qualities declared in advance, and the decision owner tells each member the confirmed tier
in person. The book and the recruitment materials need a release to cite. The department head
decided on 2026-11-28 to release it as 10.2.0. `VERSION` still names 10.1.4 and the notes wait under
`Unreleased`.

## What Changes

- Set `VERSION` to 10.2.0.
- Date the `Unreleased` notes as `[10.2.0]` and open a new empty `Unreleased`.

The guidance itself does not change in this Change; the release then follows the release contract in
`docs/governance/change-and-release.md`.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. This Change edits the release identity and notes only and uses the official no-spec marker.

## Impact

`VERSION` and `CHANGELOG.md` only. The signed `v10.2.0` tag, the Forges' Releases and their
observation follow the landed source and are not tasks of this Change.
