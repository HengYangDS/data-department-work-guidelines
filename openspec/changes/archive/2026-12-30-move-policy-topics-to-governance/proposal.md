## Why

ETHOS 0.3.0-beta.3 names the first-level directories of a documentation home as role homes and
maps `role: policy` to `governance`. The eight policy topics sit directly under `docs/`, and the
department head agreed on 2026-12-30 to move them into `docs/governance/`. The move also meets the
publication requirement's "A section moves" scenario, which conflicts with the installed docs
registry rule that current surfaces keep no locator page, and leaves the route-interpretation
review and the `normative_sources` duty without an owner.

## What Changes

- The eight topics `docs/charter.md`, `decide.md`, `deliver.md`, `data.md`, `communicate.md`,
  `human-agent.md`, `evolve.md` and `grow.md` move to `docs/governance/`; their text is unchanged.
- `docs/governance/README.md` (role `index`) becomes the directory entry for the policy home and
  names the eight topics by subject only; `docs/README.md` stays the task map and route owner.
- `.ethos/profile.toml` `normative_sources` names the new paths.
- Every in-tree link to the topics is updated, `CHANGELOG.md` relative links included, and the
  Changelog entry lists the moved paths and anchors.
- `openspec/specs/publication/spec.md` scenario "A section moves" states the no-locator rule: the
  old path keeps no pointer page, incoming links are updated in the same Change, and the Changelog
  lists the moved paths and anchors; the move stays a minor increment.
- `CONTRIBUTING.md` states the `normative_sources` update duty for a Change that adds, moves or
  retires a policy page; the review guide gains the task-route walk review.

**BREAKING**: none. Stable task-map routes keep their anchors; a citation names a signed release
tag, where the old paths remain.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `publication`: the requirement "Versions follow the compatibility of the public surface"
  rewrites its scenario "A section moves".

## Work duties

The topics' rules and duties are unchanged; only their paths move.

## Impact

`docs/governance/`, `docs/README.md`, `.ethos/profile.toml`, `CONTRIBUTING.md`, `README.md`,
`SECURITY.md`, `docs/decisions/dr-0001-human-ai-collaboration.md`, `CHANGELOG.md`,
`docs/guides/review-and-improve.md`, `openspec/specs/publication/spec.md`.
