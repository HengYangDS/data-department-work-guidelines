## Why

The rewrite DR-0006 records removes the line "Generated with Claude Code" from commit messages
and keeps each commit's tree. On 2026-12-21 the department head chose the most complete route for
it, after asking what that route is: the rebuilt history also replaces the declared private peer
identity (the GitLab peer's private address and the repository path) by its keyed marker and
maps quoted original ids to their counterparts. ETHOS's history rebuild, as readiness of a draft
rebuild record previewed on 2026-12-21, replaces a declared private peer identity by its keyed
marker and maps quoted original ids, so the rebuilt commits differ from their originals in tree
and message. At `938985fa`, the commits that reach a changed blob start at `69ce0d05`
(2026-07-21): 1,217 of the 1,282 commits on `dev` and all 55 release tags `v4.0.0` to `v11.2.0`
name one. The accepted requirement "Published history changes only by the recorded decision"
allows a rewrite that changes only the line and keeps each original's tree, and its scenario
"The rewrite would change more than the line" puts this result outside the exception. A later
rewrite needs its own decision record and a Change that amends the requirement, so this Change
does that before ETHOS runs the rewrite.

## What Changes

- A new decision record, DR-0010, records the department head's choice of 2026-12-21: the one
  rewrite DR-0006 records also replaces a declared private peer identity by its keyed marker in
  rebuilt blobs and messages and maps a quoted original id to its counterpart's id. It updates
  DR-0006 and DR-0008.
- The requirement "Published history changes only by the recorded decision" is restated: a new
  commit keeps its original's author, committer, dates and parent counterparts and its original's
  tree except where a replacement changes a blob; its message loses the line and the blank line
  above it and carries the replacements; a recreated tag is qualified by its commit being the
  counterpart of the commit its original named; and the scenario "The rewrite would change more
  than the line" names the allowed differences.
- DR-0006 and DR-0008 gain the marks DR-0010 makes; the decision index lists DR-0010; the
  release guide's preamble names DR-0010 with DR-0008; the Changelog records the change under
  `Unreleased`.

**BREAKING**: none. No rule is narrowed; one recorded exception is widened for the one rewrite
DR-0006 records.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `publication`: "Published history changes only by the recorded decision" in
  `openspec/specs/publication/spec.md` allows a rewrite that changes only the line and keeps each
  original's tree; it is restated whole to allow the two replacements and the tree, message and
  tag-qualification differences they cause.

Searched `openspec/specs` for `marker`, `private peer`, `same tree`, `rewrit`, `recreat` and
`quoted`. No other specification mentions the rewrite, a marker or a quoted id. In `publication`,
the other matches are the scenario "A tag is recreated in the decided rewrite" and the sentence
"without recreating the edition" in the scenario "A second Forge receives an already published
edition", both under "An edition is released on a Forge by that Forge's own evidence"; both stay
true as written.

## Duties

No duty of members or Agents doing the department's work changes. The rewrite is carried out by
the shared ETHOS product under DR-0006, and this Change amends what its result must meet. The
rules on that act are [guideline stewardship](../../../../docs/charter.md#guideline-stewardship),
[four non-negotiable boundaries](../../../../docs/charter.md#four-non-negotiable-boundaries),
[naming the state](../../../../docs/deliver.md#name-the-state-not-the-effort) and [evidence sets
the limit of the claim](../../../../docs/deliver.md#evidence-sets-the-limit-of-the-claim). None
changes.

## Impact

- `docs/decisions/` (new DR-0010, its register row, and the marks in DR-0006 and DR-0008),
  `docs/guides/publish-a-release.md` (the preamble), `CHANGELOG.md`, and
  `openspec/specs/publication/spec.md`.
- This Change does not run the rewrite. The rewrite changes tracked file content only in the blobs
  where it replaces a declared private peer identity or maps a quoted original id. The shared ETHOS
  product carries it out after this Change lands on `dev`; it also needs a released ETHOS rebuild
  apply, which is not in 0.2.0-beta.17, ETHOS's acceptance of markers that already stand in the
  history and equal a declared entry's marker, and the GitHub peer's role named
  `public_distribution` (a separate Change).
- Out of scope: running the rewrite, its authorizing rebuild record, the commit map, pins in
  other repositories, and the recreated tags' CI. A later Change tracks the map and checks the
  result.
