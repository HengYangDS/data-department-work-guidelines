## Why

The history rebuild DR-0006 records, as DR-0008 and DR-0010 update it, runs only when a
Change-local `rebuild.toml` authorizes it: ETHOS's requirement "A Change-local record authorizes
one history rebuild" binds the record to the accepted head `old`, the key and the declared
originals. Readiness of a draft record on a scratch copy of `ea72b3fc` (2026-12-22;
`build/evidence/dr0024-rewrite-prep/readiness-3.json`) reports the counts 73 paragraphs, 8,762
spans and 3 paths. Readiness of this Change's record on the same scratch copy (`readiness-4.json`,
head `31423a36`) reports the same counts and refuses `rebuild_original_marker`, the scratch copy's
`dev` peer states because that commit is not pushed, and a leftover scratch branch. The marker gap
stays until ETHOS accepts the five existing marker lines. This Change lands the record so the
rewrite can proceed then.

## What Changes

- `openspec/changes/remove-generated-line-from-history/rebuild.toml`, version 1, declares the
  rebuild: base `ea72b3fc`; the 55 release tags `v4.0.0` to `v11.2.0` re-tagged; `dev`, `main`
  and `candidate/dev` rebuilt at `old`; `backup/trim-pre-rewrite` and
  `refs/keep/history-repair/20260925-repair-original` retired; the three declared entries with
  their counts and witnesses; and each peer's expected state. Both Forges' `main` is declared at
  the signed `v11.2.0` commit `938985fa`, where it stands while local `main` mirrors `dev`.
- After Change `rebind-ethos-beta-18` landed on `dev` at `569aad90`, the record's `base` moves
  from `ea72b3fc` to `569aad90`; the entries, counts, refs and peers stay as landed.
- After Change `rebind-ethos-0-2-0` landed on `dev` at `e7b2c34d`, the record's `base` moves
  from `569aad90` to `e7b2c34d`; the entries, counts, refs and peers stay as landed.
- Nothing outside this Change's directory changes. The binding requires `base..old` to touch only
  the authorizing Change, so no Changelog entry, specification delta or decision record lands
  with it; the Changelog entry lands with the Change that follows the rewrite.

**BREAKING**: none.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None (`skip_specs`). Searched `openspec/specs` for `rebuild`, `history`, `record` and `rewrite`:
`publication` names the rewrite ("Published history changes only by the recorded decision") and
`guidance-discovery` the Changelog entry, and no requirement names the rebuild record. Neither
changes. The requirement that owns the record is ETHOS's `repository-governance` specification.

## Duties

No duty of members or Agents doing the department's work changes; the record authorizes a
repository history rebuild. The rules on the act include
[guideline stewardship](../../../docs/charter.md#guideline-stewardship),
[four non-negotiable boundaries](../../../docs/charter.md#four-non-negotiable-boundaries),
[naming the state](../../../docs/deliver.md#name-the-state-not-the-effort) and [evidence sets the
limit of the claim](../../../docs/deliver.md#evidence-sets-the-limit-of-the-claim). None changes.

## Impact

- `openspec/changes/remove-generated-line-from-history/` only.
- Once the record lands, a landing outside this Change on `dev` makes the record unbind
  (`rebuild_base_outside_change`); the record is then re-landed on a new base with its counts
  rechecked. Readiness stays blocked on `rebuild_original_marker` until ETHOS accepts the five
  existing marker lines.
- The rewrite itself, the commit map, the recreated tags' CI and the pins in other repositories
  stay with the Change that follows it.
