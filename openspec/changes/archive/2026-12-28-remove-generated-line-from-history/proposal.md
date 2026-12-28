## Why

The history rebuild DR-0006 records, as later records extend it, runs only when a
Change-local `rebuild.toml` authorizes it: ETHOS's requirement "A Change-local record authorizes
one history rebuild" binds the record to the accepted head `old`, the key and the declared
originals. Readiness of a draft record on a scratch copy of `24c790e1` (2026-12-22;
`build/evidence/dr0024-rewrite-prep/readiness-3.json`) reports the counts 73 paragraphs, 8,762
spans and 3 paths. Readiness of this Change's record on the same scratch copy (`readiness-4.json`,
head `31423a36`) reports the same counts and refuses `rebuild_original_marker`, the scratch copy's
`dev` peer states because that commit is not pushed, and a leftover scratch branch. The marker gap
stays until ETHOS accepts the five existing marker lines. This Change lands the record so the
rewrite can proceed once ETHOS meets the conditions under Impact.

## What Changes

- `openspec/changes/remove-generated-line-from-history/rebuild.toml`, version 1, declares the
  rebuild: base `24c790e1`; the 55 release tags `v4.0.0` to `v11.2.0` re-tagged; `dev`, `main`
  and `candidate/dev` rebuilt at `old`; `backup/trim-pre-rewrite` and
  `refs/keep/history-repair/20260925-repair-original` retired; the three declared entries with
  their counts and witnesses; and each peer's expected state. Both Forges' `main` is declared at
  `82c3c781`, where the 0.3.0-beta.1 rebind published it.
- The record gains a fourth entry: the co-author line that eight commits of 2026-12-23 carry, which
  DR-0012 adds to what the rewrite removes.
- The record's `base` follows `dev` where a landing outside this Change moved it: `24c790e1` at
  first, then `47074eab` and `d81b97c6` after two moves of the ETHOS release, `96f51297`, and now
  `82c3c781` after Change `rebind-ethos-0-3-0-beta-1` landed; with the 0.3.0-beta.1 release locked,
  this is the move made when the rewrite can run (design D6, D8).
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
[guideline stewardship](../../../../docs/charter.md#guideline-stewardship),
[four non-negotiable boundaries](../../../../docs/charter.md#four-non-negotiable-boundaries),
[naming the state](../../../../docs/deliver.md#name-the-state-not-the-effort) and [evidence sets the
limit of the claim](../../../../docs/deliver.md#evidence-sets-the-limit-of-the-claim). None changes.

## Impact

- `openspec/changes/remove-generated-line-from-history/` only.
- A landing outside this Change on `dev` unbinds the record (`rebuild_base_outside_change`). That
  blocks nothing until the rewrite can run, so the record is bound again then.
- The rewrite waits for an ETHOS release that accepts the five marker lines already in the history,
  leaves no blank line where a declared line stood (DR-0012), and can apply a rebuild. ETHOS 0.2.0
  offers only readiness.
- The rewrite itself, the commit map, the recreated tags' CI and the pins in other repositories
  stay with the Change that follows it.
