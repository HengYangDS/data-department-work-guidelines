# Proposal: deepen-contributing-entry

## Why

An architecture review of the repository on 2026-12-20 found three statements kept in more
than one file. The reason the gate registry puts a check in a proof set is repeated in
`.ethos/profile.toml` and `CONTRIBUTING.md`. `CONTRIBUTING.md` carries the change and the
release procedures in one file, and its Check table repeats the commands behind `mise run
check`. The gate registry's temporary `skills` listing names an expiry condition that no step
checks. Each edit leaves one owner per statement and keeps Contributing the one maintainer
entry.

## What Changes

- Move the release procedures out of `CONTRIBUTING.md` into `docs/guides/publish-a-release.md`
  and `docs/guides/retire-superseded-downloads.md`, with a `docs/guides/README.md` index as
  the `how-to` role home. Each old heading stays in `CONTRIBUTING.md` with one line pointing to
  the new page, and the Changelog lists both moved anchors.
- The Check section keeps `mise run check` as its one command, and its gate-registry sentence
  names what `system/gates.toml` declares without listing the proof sets. When a Change moves
  the locked ETHOS release, the section now also checks the registry's expiry condition
  against the installed product.
- `.ethos/profile.toml` points to `system/gates.toml` instead of listing the proof sets.
- `docs/decisions/dr-0008-release-before-the-rewrite.md` names the new release guide as its
  `current_owner`, a path repair with no change of meaning.
- Make a change step 4 links the release guide instead of the old `#publish-a-release` anchor.
- `CHANGELOG.md` records the moved anchors and the other edits under `Unreleased > Changed`.

## Capabilities

### New Capabilities

None. No specification is introduced (`skip_specs: true`).

### Modified Capabilities

None. `openspec/specs` was searched on 2026-12-20: `guidance-discovery`, `publication` and
`verification` hold the repository's stored requirements. The move obeys the `publication`
scenario "A section moves", the `guidance-discovery` requirement that Contributing is the one
maintainer entry, and the `verification` scenario on a declared gate; none is contradicted or
narrowed.

## Work duties

None. The Change edits the maintainer entry, the role home for its how-to pages, a profile comment,
one decision record's owner path, Make a change step 4's link and the Changelog; it alters no duty
of a member or an Agent. Searched `docs/` for statements about Contributing, the release procedure
and the gate registry: the topics mention Contributing only as the route to repository maintenance
([deliver](../../../../docs/deliver.md), [evolve](../../../../docs/evolve.md),
[task map](../../../../docs/README.md)), and state no rule on these files. Rules these edits act under
are [Make a change](../../../../CONTRIBUTING.md#make-a-change) step 4 (front matter, the wrap width and
quoting a moved rule from its source) and step 5 (`Unreleased` Changelog entries), the publication
requirement on a moved section, and the docs-registry rules on role homes and directory entrypoints;
they are obeyed and not restated. Other rules on the same acts, named as examples, are Make a change
steps 1–3 (the Work Lane, prewrite admission and `openspec new change`) and the
`openspec/config.yaml` rules for a Change's artifacts.

## Impact

`CONTRIBUTING.md` shrinks from 243 lines to 171: it keeps Set up, Make a change, Check, Prove and
land, and CI and runners, with the two pointer sections; the two guide pages hold the release
procedure with its text unchanged except for relative links. The anchors
`CONTRIBUTING.md#publish-a-release` and `CONTRIBUTING.md#retire-superseded-downloads` keep resolving
to the pointer lines, so the existing Changelog entries and DR-0008's link reach the new pages, and
the move alone takes no major increment. No specification, generated file, check or Skill changes;
no contributor command is retired.
