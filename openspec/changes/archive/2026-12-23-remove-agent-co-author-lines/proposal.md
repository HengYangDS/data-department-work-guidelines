## Why

On 2026-12-01 the repository owner decided that the commit history of the owner's repositories
carries no agent traces, agent co-authors among them ([DR-0006][dr-0006]). On 2026-12-23 an agent
session published eight commits on `dev` to both Forges, each ending with a co-author line that
names Claude Opus 5: eight of the nine commits from `40b29d9e` to `fe30769d`.

On the same day the owner chose to remove the eight lines, and the blank line above each, in the
rewrite that DR-0006 already records and that has not run yet. The requirement "Published history
changes only by the recorded decision" does not allow that: its scenario "The rewrite would change
more than the line" lists every permitted difference, and a co-author line is not among them. A
wider rewrite needs its own decision record and a Change that amends the requirement.

## What Changes

- A new decision record, DR-0012, records the owner's choice. It updates DR-0010, whose two marked
  sentences lead to it.
- The requirement "Published history changes only by the recorded decision" also lets the rewrite
  remove any co-author line that names an agent, with the blank line above it, and names DR-0012
  beside DR-0006 and DR-0010.
- Make a change in `CONTRIBUTING.md` says that a commit names no agent as author, committer or
  co-author and carries no line such as "Generated with Claude Code".
- The release guide names DR-0012 beside DR-0008 and DR-0010, the index gains its row, and the
  Changelog records the change under `Unreleased`.

**BREAKING**: none. The one recorded exception allows one more removal, in commits that the rewrite
replaces in any case.

Out of scope: running the rewrite, which stays with ETHOS; the change that ETHOS's rebuild needs,
so that no blank line stays; the entry for the line in the rebuild record of
`remove-generated-line-from-history`, which the next Change adds; publication and the Lane's
retirement, which follow the landing as workflow.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `publication`: "Published history changes only by the recorded decision" in
  `openspec/specs/publication/spec.md` is restated whole. The co-author line is added where it
  names what the rewrite removes and what a new commit may differ in, and the records that own the
  exception are named together.

`openspec/specs` was searched for co-author, agent, trailer, message and rewrite. No other
requirement speaks of a commit's message or its authors.

## Duties

No work duty of members or Agents is added, altered or removed. The new sentence in
`CONTRIBUTING.md` binds whoever commits to this repository. One rule of the topics covers the same
act: [write for fidelity, clarity and
elegance](../../../../docs/communicate.md#write-for-fidelity-clarity-and-elegance) applies to commit
messages, and it does not change. The charter and the topics were searched for co-author, commit and
attribution, and no other rule covers whom a commit names.

## Impact

- `docs/decisions/`: DR-0012, two marks in DR-0010, and the index.
- `openspec/specs/publication/spec.md`, `CONTRIBUTING.md`, `docs/guides/publish-a-release.md` and
  `CHANGELOG.md`.
- The rewrite replaces the same commits and tags as before.

[dr-0006]: ../../../../docs/decisions/dr-0006-decided-history-rewrite.md
