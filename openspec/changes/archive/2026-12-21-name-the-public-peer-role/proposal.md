## Why

The history rebuild DR-0006 records, as DR-0010 extends it, resolves its public path only from the
one peer whose role in `.ethos/release.toml` is `public_distribution`. Readiness of the draft
rebuild record on a scratch copy of `938985fa` (2026-12-21; `ethos lane repair-signature --rebuild`
on the draft record, `build/evidence/dr0024-rewrite-prep/readiness-1.json`) refuses with
`rebuild_public_peer_unresolved`, because at `ce599f40` this repository declares the GitHub peer's
role `independent_distribution`. The archived Change `amend-the-rewrite-exception` leaves the
rename to a separate Change
([its design](../2026-12-21-amend-the-rewrite-exception/design.md#context)), and this
Change does it so the authorizing rebuild record can bind.

## What Changes

- `.ethos/release.toml` names the GitHub peer's role `public_distribution` in place of
  `independent_distribution`; every other field of the declaration stays as it is.
- The Changelog records the change under `Unreleased`.

**BREAKING**: none. The role is a free string in the declaration; no specification names it, and
no other tracked file uses or reads it.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None (`skip_specs`). Searched `openspec/specs` for `independent_distribution`,
`public_distribution` and `role`; no requirement names the peer role. The only other match for
`role` is "the shared roles" in `guidance-discovery`, about people's roles, not a peer's.

## Duties

No duty of members or Agents doing the department's work changes; the rename is repository
configuration. The rules on the act include
[guideline stewardship](../../../../docs/charter.md#guideline-stewardship),
[four non-negotiable boundaries](../../../../docs/charter.md#four-non-negotiable-boundaries),
[naming the state](../../../../docs/deliver.md#name-the-state-not-the-effort) and [evidence sets the
limit of the claim](../../../../docs/deliver.md#evidence-sets-the-limit-of-the-claim). None changes.

## Impact

- `.ethos/release.toml` and `CHANGELOG.md`.
- The rename is one of the three prerequisites the authorizing rebuild record waits for, beside
  ETHOS's acceptance of the five existing marker lines and its released rebuild apply. This Change
  does not run the rewrite or write the rebuild record.
