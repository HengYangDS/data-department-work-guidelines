## Why

Since the 11.1.0 edition Change's archive (`0d873cf7`), `dev` has taken six archived Changes:
`git log --diff-filter=A --name-only 0d873cf7..9937ae8f --
'openspec/changes/archive/*/proposal.md'` lists six. `Unreleased` in
[the Changelog](../../../../CHANGELOG.md) holds one Added and nine Changed entries. They add or
change:

- DR-0009, which records that CI runs only on ARM macOS on both Forges;
- the locked ETHOS release (0.2.0-beta.17) and the generated GitHub upload step;
- the release and superseded-download procedures, moved from `CONTRIBUTING.md` to `docs/guides/`
  with the old headings kept, `CONTRIBUTING.md`'s Check section keeping `mise run check` as its
  one command and pointing to the gate registry instead of listing the gates, `.ethos/profile.toml`
  pointing to the registry, and DR-0008 naming the release guide as its `current_owner`;
- the repository's attributes, ignore and Mise configuration files, its Skill proof command, its
  GitLab cache key, the task map and the second cause of a refused push in Prove and land.

No entry removes or narrows a normative duty, a stable member or Agent route, or a contributor
command — the public surface [publication](../../../specs/publication/spec.md) defines — and no
entry is an incompatible change. The publication requirement "Versions follow the compatibility
of the public surface" takes a minor increment for compatible additions, so the next edition is
11.2.0.

## What Changes

- `VERSION` moves from 11.1.0 to 11.2.0, and the prepared source lands on `dev`.
- `Unreleased` stays as it is until the cut. Steps 3 to 5 of
  [publishing a release](../../../../docs/guides/publish-a-release.md#publish-a-release) move it
  under a dated heading, sign the tag, create the Release on each peer and check the links. The
  department head said 「不要等，能做的现在做」 on 2026-12-21 (O28 in
  `build/evidence/owner-words.md`); the record marks its reading of that word as likely and not yet
  restated to the head, and that reading admits the `main` push, the tag and the Release now.
- No specification, topic, check or contributor command changes for this release.

Out of scope: the one rewrite of published history that DR-0006 records, which has not run and
that ETHOS carries out under its own governance; DR-0008 covers any edition released before it
runs.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `openspec/specs` was searched for version, release, publication and edition. The publication
requirements govern the edition this Change prepares and change none of their text, so
`.openspec.yaml` sets `skip_specs: true`.

## Duties

No duty of members or Agents doing the department's work changes. Publishing an edition is a
maintainer act, and these are all the rules on it in the charter and the topics, found by searching
both for tag, release, edition, publish and publication:
[guideline stewardship](../../../../docs/charter.md#guideline-stewardship), on what `VERSION` names
and on using the signed tag for exact released content; the
[fourth non-negotiable boundary](../../../../docs/charter.md#four-non-negotiable-boundaries), on
claimed completion; and, in [delivery](../../../../docs/deliver.md),
[naming the state](../../../../docs/deliver.md#name-the-state-not-the-effort), whose "Published"
state may not be inferred from verification, and
[evidence setting the limit of the claim](../../../../docs/deliver.md#evidence-sets-the-limit-of-the-claim),
whose rows say a merged change is not yet published and a published revision not yet in effect. The
other matches govern other acts, for example data production releases in
[data](../../../../docs/data.md), release readiness and the release of a blocked state in
[decisions](../../../../docs/decide.md), and, in [growth](../../../../docs/grow.md), a rule on delegations
that applies from the first period after the edition that publishes it. None changes; the tag stays
signed and each Forge's release still needs its own evidence.

## Impact

- `VERSION` and the Change's OpenSpec artifacts.
- Both Forges receive the edition through the steps in
  [publishing a release](../../../../docs/guides/publish-a-release.md); source jobs, the signed
  tag and the Release are observed per peer, and neither peer's evidence substitutes for the
  other's.
