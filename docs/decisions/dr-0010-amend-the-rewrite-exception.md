---
subject: data-department-work-guidelines:decision:amend-the-rewrite-exception
role: decision
state: canonical
decision_id: DR-0010
decision_status: accepted
date: 2026-12-21
relations:
  current_owner: ../../openspec/specs/publication/spec.md
  updates:
    - DR-0006
    - DR-0008
  updated_by:
    - DR-0012
    - DR-0013
---

# DR-0010: The Rewrite Also Replaces the Private Peer Identity

## Context

On 2026-12-21 the department head chose the most complete route for the rewrite DR-0006 records,
after asking what that route is. DR-0006's rewrite removes the line "Generated with Claude Code"
from commit messages and keeps each commit's tree. The history rebuild that ETHOS carries out
replaces a declared private peer identity by its keyed marker in rebuilt blobs and messages, and
maps a quoted original id to its counterpart's id. Readiness of a draft rebuild record at `938985fa`
on 2026-12-21 reported that, for this history, the private peer identity the record must declare
occurs 8,762 times in historical blobs from `bddf1844` (2026-10-02), its path 3 times in historical
blobs from `69ce0d05` (2026-07-21), and quoted original ids stand in blobs and commit messages. The
rebuilt commits would therefore start at `69ce0d05` (2026-07-21): 1,217 of the 1,282 commits on
`dev` at `938985fa`, and all 55 release tags `v4.0.0` to `v11.2.0` name a commit that reaches a
changed blob.

The requirement "Published history changes only by the recorded decision" allows a rewrite that
changes only the line and the blank line above it and keeps each original's tree, so its scenario
"The rewrite would change more than the line" puts this result outside the exception. Five marker
lines that commit `50fb06c8` (2026-11-12) wrote into four blobs already equal the marker of the
declared entry under the recorded key: three in the tree at `938985fa`
(`docs/decisions/dr-0001-human-ai-collaboration.md` line 56, and
`docs/decisions/dr-0004-official-lifecycle.md` lines 72 and 74) and two in
`openspec/changes/archive/2026-10-24-native-document-quality/design.md` (lines 475 and 477 at
`50fb06c8`), a file retired at `34d18559`.

## Decision

The department head chose the wider rewrite. The one rewrite DR-0006 records also replaces every
occurrence of a declared private peer identity in rebuilt blobs and messages by its keyed marker,
and maps every quoted original id in them to its counterpart's id. (Added to by
[DR-0012](dr-0012-remove-agent-co-author-lines.md).) A marker an original already carries stays as
it is when it equals the marker of a declared entry, because it names the same identity.

The requirement
[Published history changes only by the recorded decision](../../openspec/specs/publication/spec.md)
is amended to allow these replacements: a new commit keeps its original's author, committer,
dates and parent counterparts, its original's tree except where a replacement changes a blob, and
its original's message without the line and the blank line above it and with the replacements
applied. (Added to by [DR-0012](dr-0012-remove-agent-co-author-lines.md).) A recreated tag is
qualified by its commit being the counterpart of the commit its original named. Everything else
DR-0006 and DR-0008 say stands, including the commit map, the full-id pins and the protections.
(Added to by [DR-0013](dr-0013-recreate-forge-projects.md).)

## Alternatives Rejected

- Removing only the line, the narrower route put on 2026-12-21 and recommended before the
  department head asked for the most complete one: the rebuilt history would still carry the
  private peer identity in its blobs and the old commit ids where they are quoted, and it needs a
  rebuild that leaves a declared identity in place, which readiness refuses.
- Letting a later rewrite replace a private identity without its own decision record: DR-0006
  keeps one recorded exception, and every later rewrite needs its own decision record and Change.

## Consequences and Boundary

The replaced commits start at `69ce0d05`, and all 55 release tags, which descend from it, are
recreated: the 36 earlier tags `v4.0.0` to `v7.0.12` and the 19 later tags `v8.0.0` to `v11.2.0`
(the sixteen DR-0006 counted, `v11.0.0`, and the editions released since).

The rebuilt commits' trees differ from their originals where a blob changes: the rebuilt tree
holds the keyed marker where the original held the private peer identity and the counterpart's id
where the original quoted an original id. The rebuilt `v11.0.0` therefore carries the mapped ids,
not the original ids, replacing DR-0008's consequence that a recreated commit keeps its original's
tree; the files DR-0005 links stay at the same paths in the rebuilt `v10.3.0`, with their content
changed only by the replacements. The commit map stays the way archived text and records that
cite a replaced commit resolve.

The five marker lines already in the history equal the declared entry's marker under the recorded
key, so the rebuilt history keeps them. The key stays in its current store; the rebuild record holds
only keyed digests, and a marker names no host, port or path.

Clones made before the rewrite diverge from both Forges and must be cloned again or reset, as
DR-0006 says. Running the rewrite stays with ETHOS; the commit map, the pins in other
repositories and the recreated tags' CI stay with the Change that follows it.

## Evidence and Revisit

The department head chose the complete route on 2026-12-21, after asking what the most complete way
is. The counts come from Git at `938985fa` on that day: 1,217 of the 1,282 commits on `dev` descend
from `69ce0d05` including itself, and 55 tags name commits reaching the declared replacements. The
replaced occurrences and quoted ids are those ETHOS readiness reported for the draft rebuild record
on a scratch copy of `938985fa` on 2026-12-21. Revisit if the result of the rebuild would change
more than the amended requirement allows, or if the rewrite is abandoned or replaced.
