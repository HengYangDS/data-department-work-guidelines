---
subject: data-department-work-guidelines:decision:release-before-the-rewrite
role: decision
state: canonical
decision_id: DR-0008
decision_status: accepted
date: 2026-12-11
relations:
  current_owner: ../guides/publish-a-release.md
  updates: DR-0006
  updated_by: DR-0010
---

# DR-0008: Release Before the Rewrite

## Context

On 2026-12-03 the department head chose that 11.0.0 waits for the rewrite DR-0006 records, and
the release steps said that the next edition waits until the accepted branch tracks the rewrite's
commit map. ETHOS carries out that rewrite with its history rebuild, whose second landing applies
a rewrite and is not built: ETHOS's `dev` at `66d22b66`, read on 2026-12-11, holds no active Change
for it. On 2026-12-03 the department head placed that landing in ETHOS's first batch after 0.2.0,
as the ETHOS product session relayed his word, and that session estimated the earliest date as
2027-01-02. This repository had set `VERSION` to 11.0.0 with its notes under `Unreleased`, and
`dev` on both Forges has carried that number since 2026-12-11.

DR-0006 counted the release tags the rewrite recreates when the department head decided: sixteen,
`v8.0.0` to `v10.3.0`. Removing the line from the oldest commit it ends gives new ids to that
commit and every later one, so an edition released before the rewrite adds a tag that the rewrite
also recreates.

On 2026-12-11 the department head chose, among four routes put to him, to release 11.0.0 before
the rewrite rather than wait.

## Decision

The edition 11.0.0 is released before the rewrite. The rewrite therefore recreates every release tag
on a commit it replaces and published before it runs: the sixteen DR-0006 counted, `v11.0.0`, and
any later edition released before the run. (Added to by
[DR-0010](dr-0010-amend-the-rewrite-exception.md).) The commit map is due before the first edition
released after the rewrite; an edition released before the rewrite needs no commit map. Everything
else DR-0006 says stands.

## Alternatives Rejected

- Waiting for ETHOS's second landing, the order chosen on 2026-12-03, leaves `dev` naming an
  untagged edition for weeks, under a date this repository does not control.
- Rewriting the history here, outside ETHOS, would finish now, but DR-0006 names ETHOS as the
  executor, and the publication requirement allows no history change outside the recorded
  decision.
- Asking ETHOS to bring its second landing forward displaces the work planned before its 0.2.0
  release, and the department head did not take it.

## Consequences and Boundary

The rewrite recreates `v11.0.0` and its Release, and any later edition released before it runs,
under the conditions of the publication requirement
[Published history changes only by the recorded decision](../../openspec/specs/publication/spec.md).

The edition gives up one thing the earlier order kept: 11.0.0's tree cites commits that the rewrite
replaces, among them DR-0005's three links at `019e53b9`, DR-0006's `3f9ee3aa`, DR-0007's `69c215c4`
and ids in archived Changes. A recreated commit keeps its original's tree, so `v11.0.0` carries
those citations for good. (Replaced by [DR-0010](dr-0010-amend-the-rewrite-exception.md).) They
resolve through the commit map, and the files that DR-0005 links stay readable at the recreated
`v10.3.0`, whose tree is unchanged. (Replaced by [DR-0010](dr-0010-amend-the-rewrite-exception.md).)
Correcting the live citations on `dev` stays with the Change that follows the rewrite.

This record decides an order and its consequence for the tag set. The release steps stay with
[Contributing](../../CONTRIBUTING.md#publish-a-release), and a later rewrite of any kind still needs
its own decision record and Change.

## Evidence and Revisit

The department head decided on 2026-12-11, answering the four routes put to him. Git at
`3049e147` holds 52 release tags; sixteen of them, `v8.0.0` to `v10.3.0`, name commits that
descend from `65b59dcc`, the oldest commit the rewrite replaces. `v11.0.0` enters the set when the
Change `cut-release-11-0-0` tags it. Revisit if the rewrite is abandoned or replaced, or if an
edition is released after the rewrite before its commit map lands.
