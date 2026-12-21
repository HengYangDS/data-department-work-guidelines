## Why

The history rebuild DR-0006 records, as DR-0008 and DR-0010 update it, runs only when a
Change-local `rebuild.toml` authorizes it: ETHOS's requirement "A Change-local record authorizes
one history rebuild" binds the record to the accepted head `old`, the key and the declared
originals. Readiness of a draft record on a scratch copy of `ea72b3fc` (2026-12-22;
`build/evidence/dr0024-rewrite-prep/readiness-3.json`) reports the counts 73 paragraphs, 8,762
spans and 3 paths, and refuses `rebuild_original_marker` and the peer states of the scratch
copy's record commit that was not pushed. This Change lands that record so the rewrite can
proceed once ETHOS accepts the five existing marker lines.

## What Changes

- `openspec/changes/remove-generated-line-from-history/rebuild.toml`, version 1, declares the
  rebuild: base `ea72b3fc`; the 55 release tags `v4.0.0` to `v11.2.0` re-tagged; `dev`, `main`
  and `candidate/dev` rebuilt at `old`; `backup/trim-pre-rewrite` and
  `refs/keep/history-repair/20260925-repair-original` retired; the three declared entries with
  their counts and witnesses; and each peer's expected state. Both Forges' `main` is declared at
  the signed `v11.2.0` commit `938985fa`, where it stands while local `main` mirrors `dev`.
- Nothing outside this Change's directory changes. The binding requires `base..old` to touch only
  the authorizing Change, so no Changelog entry, specification delta or decision record lands
  with it; the Changelog entry lands with the Change that follows the rewrite.

**BREAKING**: none.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None (`skip_specs`). Searched `openspec/specs` for `rebuild`, `history`, `record` and `rewrite`;
no requirement names the rebuild record. The requirement that owns it is ETHOS's
`repository-governance` specification.

## Duties

No duty of members or Agents doing the department's work changes; the record authorizes a
repository history rebuild. The rules on the act include
[guideline stewardship](../../../../docs/charter.md#guideline-stewardship),
[four non-negotiable boundaries](../../../../docs/charter.md#four-non-negotiable-boundaries),
[naming the state](../../../../docs/deliver.md#name-the-state-not-the-effort) and [evidence sets the
limit of the claim](../../../../docs/deliver.md#evidence-sets-the-limit-of-the-claim). None changes.

## Impact

- `openspec/changes/remove-generated-line-from-history/` only.
- Once the record lands, no other Change can land on `dev` until ETHOS applies the rewrite,
  because `base..old` must touch only this Change. Readiness stays blocked on
  `rebuild_original_marker` until ETHOS accepts the five existing marker lines.
- The rewrite itself, the commit map, the recreated tags' CI and the pins in other repositories
  stay with the Change that follows it.
