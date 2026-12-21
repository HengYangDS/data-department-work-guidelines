## Context

See [proposal.md](proposal.md). The rewrite is the one DR-0006 records, and the requirement
[Published history changes only by the recorded decision](../../../openspec/specs/publication/spec.md)
owns what its result must meet. Read on 2026-12-21 at `938985fa`:

- The requirement's scenario "The decided rewrite reaches a peer" requires each new commit to have
  its original's tree, and "The rewrite would change more than the line" refuses any other
  difference; "A recreated tag is qualified" qualifies a recreated tag by its commit having the
  same tree as the commit its original named.
- ETHOS 0.2.0-beta.17 offers the history rebuild as a readiness preview only
  (`ethos lane repair-signature --rebuild`); its apply is not in the released product. Readiness of
  the draft rebuild record on a scratch copy of `938985fa` (2026-12-21) reports what the rebuild
  would change: 73 paragraphs holding the line "Generated with Claude Code"; 8,762 occurrences of
  the declared private peer identity in historical blobs from `bddf1844` (2026-10-02); 3 occurrences
  of its path in historical blobs from `69ce0d05` (2026-07-21); and quoted original ids in blobs and
  commit messages, which it maps to their counterparts. The first affected commit is `69ce0d05`
  (2026-07-21): 1,217 of the 1,282 commits on `dev` at `938985fa`
  (`git rev-list --count 69ce0d05^..dev`, `git rev-list --count dev`), and all 55 tags `v4.0.0` to
  `v11.2.0` (`git tag`).
- The rebuild refuses an original that already holds a redaction marker (`rebuild_original_marker`).
  Five marker lines that commit `50fb06c8` (2026-11-12) wrote into four blobs stand in the history:
  three in the current tree (`docs/decisions/dr-0001-human-ai-collaboration.md:56` and
  `docs/decisions/dr-0004-official-lifecycle.md:72` and `:74`) and two in
  `openspec/changes/archive/2026-10-24-native-document-quality/design.md` (lines 475 and 477 at
  `50fb06c8`), a file retired at `34d18559`. Each equals the marker of the declared entry under the
  recorded key.
- The rebuild resolves its public path only from the one peer whose role in `.ethos/release.toml`
  is `public_distribution`; this repository declares GitHub's role `independent_distribution`
  (`rebuild_public_peer_unresolved`). A separate Change renames the role before the authorizing
  rebuild record binds.

## Goals / Non-Goals

**Goals:**

- The requirement allows exactly the rebuild result the department head chose on 2026-12-21, and
  states what that result must keep, so a reviewer can check it against the result.
- DR-0006 and DR-0008 carry marks that lead a reader of either to DR-0010.

**Non-Goals:**

- Carrying out the rewrite, writing the rebuild record, or changing ETHOS.
- Changing any other requirement; this Change changes no tracked file for the rewrite, which changes
  tracked file content only where a blob holds a declared private peer identity or quotes a replaced
  id.

## Decisions

### D1. The requirement owns the conditions; DR-0010 owns the choice

As in the Change that added the requirement, the conditions a reviewer checks against the
result of the rebuild belong in the specification, and DR-0010 records the choice and its costs.
DR-0010 `updates` DR-0006 and DR-0008 rather than superseding them: both records still hold what
DR-0010 does not restate.

### D2. Name the replacements positively

The requirement names two replacements — a declared private peer identity replaced by its keyed
marker, and a quoted original id replaced by its counterpart's id — and a third rule: a marker the
original already carries stays as it is when it equals the marker of a declared entry. The five
marker lines of 2026-11-12 equal the declared entry's marker under the recorded key, so the rebuilt
history keeps them, and a reader sees the marker form the repository already uses.

### D3. Counterpart identity replaces tree identity for a recreated tag

The Change of 2026-12-01 qualified a recreated tag by its commit having its original's tree
because no blob changed. Under DR-0010 a rebuilt commit's tree holds the same entries with a
different blob only where a replacement changes it, so the scenario qualifies a recreated tag by
its commit being the counterpart of the commit its original named. The declared source jobs stay
required at the new heads of `dev` and `main`; a tag push's own jobs are still recorded, not
required.

### D4. The refusal scenario lists every allowed difference

The scenario "The rewrite would change more than the line" keeps its name, so the delta retains
every scenario the specification has, and lists the line, the blank line above it, the parents'
ids, the signature, the two replacements and a recreated tag's name or message. Anything else
stays outside the exception.

### D5. What stays as it was

The rewrite remains the one exception, carried out by ETHOS; the commit map, the full-id pins in
other repositories, the protection of `dev`, `main` and `v*`, and each Release's original notes
are unchanged. The five existing marker lines are not new writes: the rebuilt history keeps them
because they name the same identity.

## Risks / Trade-offs

- [ETHOS's rebuild apply is not in the released product] → this Change only amends the
  requirement; the rewrite waits for the released apply.
- [The GitHub peer's role is `independent_distribution`] → a separate Change renames it to
  `public_distribution`; until then the rebuild record cannot bind.
- [Five marker lines already stand in the history and readiness refuses them] → ETHOS is asked to
  accept a marker that equals a declared entry's marker; until then the rewrite cannot be
  authorized. The requirement states the rule the rebuilt history must meet.
- [A recreated tag's tree no longer equals its original's tree] → qualification moves to the
  counterpart identity (D3); the Change that follows the rewrite checks each recreated tag.
- [A reader of DR-0008 still reads "a recreated commit keeps its original's tree"] → the two
  sentences that say so carry the mark that leads to DR-0010, and DR-0010 restates them.

## Migration Plan

This Change lands on `dev` first. The GitHub role rename, ETHOS's marker rule and its released
rebuild apply follow, each on its own; the authorizing Change then binds the rebuild record and
ETHOS runs the rewrite. Before the rewrite is published, rolling back is reverting this Change.
