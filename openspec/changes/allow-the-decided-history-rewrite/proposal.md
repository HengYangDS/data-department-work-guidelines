# Proposal

## Why

On 2026-12-01 the repository owner decided to remove agent traces from the commit history of the
owner's repositories, including the line `Generated with Claude Code` that ends 73 commit messages
on `dev` here (2026-10-23 to 2026-11-04, read with `git log dev --grep`). Removing it from the
oldest of them, `65b59dcc`, gives new ids to that commit and every later one: 290 of the 1,008
commits on `dev`, under 16 of the 52 signed release tags, `v8.0.0` to `v10.3.0` (counted with
`git rev-list` and `git merge-base --is-ancestor` at `3f9ee3aa`). The current rules forbid
rewriting published history, force pushes and recreating a tag, so they must change before the
rewrite. The owner chose a recorded one-time exception over a standing rule.

## What Changes

- A new decision record, DR-0006, records the owner's decision, why it is an exception and not a
  standing rule, and what it costs.
- A new requirement states that published commits and signed release tags are never rewritten,
  recreated or deleted, except in that one rewrite, and sets what the rewrite must keep: each
  commit's tree, author, dates and parents, and each tag's name and message.
- The commit-graph requirement and the repository change and release page point to that exception
  instead of forbidding every force push without one.
- The download-retention requirement says what it always meant: retirement of downloads never
  rewrites or deletes signed tags, source, release notes or acceptance evidence.
- The release procedure in `CONTRIBUTING.md` names the exception where it says that it does not
  recreate tags.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `repository-governance`: "Publication peers preserve the governed commit graph" forbids
  rewriting accepted parent provenance and every force push; it gains a pointer to the exception.
  A new requirement owns the exception and its conditions.
- `publication`: "Remote download retention is bounded and truthful" says signed tags, source,
  original release notes and historical acceptance evidence are never rewritten or deleted; its
  sentence is scoped to the retirement it governs.

Searched `openspec/specs` for the stems `recreat` and `rewrit`, and for force push, immutable,
signed tag, tag object and commit graph. Two other matches do not contradict the rewrite: the publication scenario "A second
Forge receives an already published edition" governs synchronizing one edition to a second peer,
and guidance-discovery's "immutable historical text and evidence" governs the text of guidance
topics, which the rewrite does not change.

## Impact

- `docs/decisions/` (new DR-0006 and its register row), `docs/governance/change-and-release.md`,
  `CONTRIBUTING.md`, `CHANGELOG.md`, and the two specifications.
- No tracked file's content changes in the rewrite itself, and this Change does not run it. The
  shared ETHOS product carries it out, after this Change lands on `dev`.
- Clones made before the rewrite diverge from both Forges afterwards and must be cloned again or
  reset.
- Out of scope: the rewrite, its old-to-new commit map, and the film repositories that pin the
  `v8.0.0` commit `b9da15d3` by full id. A later Change tracks the map and checks the result.
