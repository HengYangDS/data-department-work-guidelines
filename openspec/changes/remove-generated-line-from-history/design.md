## Context

See [proposal.md](proposal.md). The record this Change lands is the one ETHOS's requirement "A
Change-local record authorizes one history rebuild" binds: `rebuild.toml` in the authorizing
Change's directory, read at the accepted head `old`, with `base..old` touching only that Change
and the refs to move equal to the record's ref set. Read at `ea72b3fc` on 2026-12-22:

- Local `dev`, `candidate/dev` and `main` are at `ea72b3fc`; `[release] mirror = "accepted_ff"`
  in `.ethos/release.toml` keeps local `main` at `dev`. Both Forges' `dev` is `ea72b3fc` and
  both Forges' `main` is `938985fa` (`git ls-remote --heads github` and `gitlab`), the signed
  `v11.2.0` release commit (`git show -s --format=%G? 938985fa` reads `G`), an ancestor of
  `ea72b3fc`.
- Local refs outside the allowlist are `dev`, `main`, `candidate/dev`, `backup/trim-pre-rewrite`
  (`bb5bfeca`), `refs/keep/history-repair/20260925-repair-original` (`a970fb8a`) and the 55
  tags `v4.0.0` to `v11.2.0` (`git for-each-ref refs/heads refs/keep refs/tags`). That command
  also lists the Lane's `work/` branch while the Lane exists; retirement deletes it, and readiness
  runs after retirement, because readiness refuses any undeclared local ref
  (`rebuild_ref_undeclared:<ref>`).
- Readiness of a draft record at base `ea72b3fc` on a scratch copy (`readiness-3.json`,
  2026-12-22 01:46–01:57, head `284fb164`) reports counts paragraphs [73], spans [8762],
  paths [3]; quoted ids in blobs 2,691 commits and 9 tags, and 20 in commit messages; and gaps
  `rebuild_original_marker` and the scratch copy's peer states for `dev` and `main` on both
  Forges, because the draft declared `main`'s peers as `old` and its commit was not pushed.
  Readiness of this Change's record, byte-identical to the landed `rebuild.toml`, on the same
  scratch copy (`readiness-4.json`, 02:35–02:45, head `31423a36`) reports the same counts and
  gaps `rebuild_original_marker`, `rebuild_ref_undeclared:refs/heads/scope-test` (a leftover
  scratch branch) and the scratch copy's `dev` peer states; it reports no gap for `main`'s peers.
  The marker gap stays until ETHOS accepts the five existing marker lines.
- The record's path must have exactly four parts, `openspec/changes/<id>/rebuild.toml`; a path
  under `openspec/changes/archive/` is refused (`rebuild_record_path_invalid`), and
  `base..old` is refused when any touched path is outside the record's Change directory
  (`rebuild_base_outside_change`). A DDWG archive commit moves the Change directory to
  `openspec/changes/archive/<date>-<id>/`; on a scratch copy of `ea72b3fc` (2026-12-22) the
  archive commit lists both the active and the archive path in
  `git log --format= --name-only -m --no-renames base..old`, so either record path leaves
  outside paths.

## Goals / Non-Goals

**Goals:**

- Land version 1 of the record at `openspec/changes/remove-generated-line-from-history/rebuild.toml`
  so ETHOS readiness can pass once it accepts the five existing marker lines, and ETHOS can
  apply the history rebuild DR-0006 records, as later records extend it.

**Non-Goals:**

- Running the rewrite, which stays with ETHOS, and changing ETHOS.
- Archiving this Change before the rewrite applies, or touching any path outside this Change's
  directory.
- The commit map, the recreated tags' CI, the pins in other repositories and the Changelog entry,
  which stay with the Change that follows the rewrite.

## Decisions

### D1. The Change lands unarchived and stays active until the rewrite applies

ETHOS reads the record at `openspec/changes/<id>/rebuild.toml` and requires `base..old` to touch
only that directory. An archive commit moves the Change to `openspec/changes/archive/<date>-<id>/`
and its touched paths include both directories, so an archived authorizing Change fails the
binding, and the archived path is refused outright. The record therefore lands in the active
Change directory, and the Change is archived only after the rewrite applies. The rule in
CONTRIBUTING that a Change which still owes delivery stays active until it has it fits: the
rewrite is the delivery this Change owes. The alternative, archiving before landing as other
Changes do, is refused by the binding.

### D2. The Change touches only its own directory

The same binding refuses any path outside the Change directory between `base` and `old`, so this
Change carries no Changelog entry, no specification delta and no decision record. The Changelog
entry lands with the Change that follows the rewrite. The alternative, recording the change under
`Unreleased` as CONTRIBUTING step 5 asks, would make the record unbind.

### D3. Both Forges' `main` is declared at the commit it holds

Local `main` mirrors `dev` and resolves `old`, but both Forges' `main` stands at the commit the
release branch last moved to. When this Change was written that was `938985fa`, the `v11.2.0`
release commit; the record declares `peers = { gitlab = …, github = … }` for `main` rather than
`old`; readiness expects each peer's `main` at that commit, and the rebuild moves it to its
counterpart. Change `rebind-ethos-0-3-0-beta-1` then published `refs/heads/main` at `ee472d7b` to
both Forges, so the record now declares `ee472d7b` there (D9).

### D4. The record's entries come from the keyed scan at base `ea72b3fc`

The first three entries — paragraphs 73, spans 8,762, paths 3 — carry the counts readiness reports
at base `ea72b3fc`; their digests and witnesses are the draft record's, generated by the keyed
scan `gen_record_ea.py` (readiness reports counts by index and no digest or witness). Readiness of
this record on the scratch copy (`readiness-4.json`) reports no count or witness gap. The record
names its key only by generation `b98747757ae3aee7` and no credential store. The 55 tags are
`retag` and the two local-only refs are `retire`. The record's `reason` names DR-0006, DR-0008,
DR-0010 and DR-0012.

### D5. `skip_specs` is set in `.openspec.yaml`

No requirement of this repository changes; the record is a Change-local artifact that ETHOS's
`repository-governance` specification owns. Searched `openspec/specs` for `rebuild`, `history`,
`record` and `rewrite`: `publication` names the rewrite and `guidance-discovery` the Changelog
entry; neither changes.

### D6. The base follows `dev` when the rewrite can run

A landing outside this Change makes `base..old` list paths that the binding refuses, so `base` has
to follow `dev`. It moved after each move of the ETHOS release (`569aad90`, `e7b2c34d`) and moves
now to `6d5b90f8`, with the entry of D7. An unbound record blocks only the rewrite and its
readiness, and the rewrite waits for an ETHOS release anyway. Locking that release is itself an
outside landing. `base` therefore moves next when that release is locked, and not after each
landing before it.

ETHOS reads `base` only as an ancestor of `old` whose diff touches only this Change. Readiness
counts occurrences in the refs' whole history, so a move of `base` changes no entry, but commits
that land before the rewrite join that history. If readiness then reports a count gap, the keyed
scan regenerates the entries.

### D7. The co-author line is a fourth entry

DR-0012 lets the rewrite remove co-author lines that name an agent. The record declares the one
such line as a `trailers` entry with count 8 and the oldest of its commits, `40b29d9e`, as witness.
Its digest comes from ETHOS 0.2.0's own functions and the recorded key. Readiness does not report a
co-author line that no entry declares, so the count is compared with ETHOS's census, which finds 8
trailers under local branches. The census runs again when `base` moves next.

### D8. Re-anchor the base on the accepted head after the 0.3.0-beta.1 rebind

Change `rebind-ethos-0-3-0-beta-1` landed on `dev` at `ee472d7b` (its archive commit), so
`6d5b90f8..old` now lists the paths the rebind touched outside this Change and the binding's scope check
refuses the record. With the 0.3.0-beta.1 release locked, `base` moves to `ee472d7b`; as D6 notes,
`base` enters only the binding's scope check, so the entries, their counts and their witnesses stay
as landed.

### D9. Both Forges' `main` moved to `ee472d7b` with the 0.3.0-beta.1 rebind

Change `rebind-ethos-0-3-0-beta-1` published both `dev` and `main` at `ee472d7b` to both Forges, so
the record's `peers` for `refs/heads/main` moves from `938985fa` to `ee472d7b`, where each peer
stands before the rewrite. Readiness then reports no `rebuild_peer_state` gap for `main`.

## Risks / Trade-offs

- [Readiness stays blocked on `rebuild_original_marker`] → ETHOS's design-build session takes the
  correction; readiness passes only after a release that accepts the five existing marker lines.
- [A landing outside this Change on `dev` makes the record unbind] → the binding requires
  `base..old` to touch only this Change; the record is re-landed on a new base when the rewrite can
  run (D6).
- [An unbound record is forgotten and the rewrite is refused] → readiness names the gap
  (`rebuild_base_outside_change`), task 5.2 stays open until the last move, and the rewrite cannot
  start on an unbound record.
- [Another agent line enters the history before the rewrite] → `CONTRIBUTING.md` forbids it, and
  the census of task 5.2 would show it.

## Migration Plan

This Change lands on `dev` and is published to both Forges' `dev`, and the Lane retires, deleting
its `work/` branch. When an ETHOS release that can apply the rewrite is locked, task 5.2 binds the
record again and readiness runs until it passes; ETHOS then applies the rewrite. After the rewrite
applies, the Change that follows archives this Change, lands the commit map, records the recreated
tags' CI and the pins in other repositories, and adds the Changelog entry. Before the rewrite
applies, rolling back is reverting this Change's commits.
