# Proposal

## Why

On 2026-12-01 the repository owner decided to remove agent traces from the commit history of the
owner's repositories, including the line `Generated with Claude Code` that ends 73 commit messages
on `dev` here (2026-10-23 to 2026-11-04, read with `git log dev --grep`). Removing it from the
oldest of them, `65b59dcc`, gives new ids to that commit and every later one: at `3f9ee3aa`, 290 of
the 1,008 commits on `dev`, and 16 of the 52 signed release tags, `v8.0.0` to `v10.3.0`, point at
them (counted with `git rev-list` and `git merge-base --is-ancestor`). This Change's own commits
come later and change too. The current rules forbid rewriting published history, force pushes and
recreating a tag, so they must change before the rewrite. The owner chose a recorded one-time
exception over a standing rule.

## What Changes

- A new decision record, DR-0006, records the owner's decision, why it is an exception and not a
  standing rule, and what it costs.
- A new requirement states that commits published on `dev` and `main`, signed tags, original
  release notes and historical acceptance evidence are never rewritten, recreated or deleted,
  except in that one rewrite, and sets what the rewrite must keep and in what batch it is
  published: each commit's tree, author, committer and dates, with the counterparts of its parents;
  each tag's name and message; each Release's notes; the protection of `dev`, `main` and `v*` tags;
  and the full-id pins of replaced commits in other repositories, moved in the same batch.
- The commit-graph requirement and the repository change and release page point to that exception
  instead of forbidding every force push without one.
- The download-retention requirement says that retiring downloads never rewrites or deletes signed
  tags, source, release notes or acceptance evidence; the general rule moves to the new
  requirement.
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
- `publication`: "Release operations are reproducible from the contributor route" keeps a peer's
  claim open while its source jobs are unobserved, and does not let an earlier tag job substitute
  (scenario "One publication or host qualification is missing"); "Per-Forge runner isolation
  protects source verification" requires source jobs at a release-cut commit before its tag is
  first created (scenario "Release-cut source differs from an earlier accepted source"). Each
  gains a pointer: the 16 recreated tags are qualified by tree identity, as the new requirement's
  scenario "A recreated tag is qualified" says.

Searched `openspec/specs` for the stems `recreat` and `rewrit`, and for force push, immutable,
signed tag, tag object, commit graph and release-cut. Two other matches do not contradict the
rewrite: the publication scenario "A second Forge receives an already published edition" governs
synchronizing one edition to a second peer, and guidance-discovery's "immutable historical text and
evidence" governs the text of guidance topics, which the rewrite does not change.

## Impact

- `docs/decisions/` (new DR-0006 and its register row), `docs/governance/change-and-release.md`,
  `CONTRIBUTING.md`, `CHANGELOG.md`, and the two specifications.
- No tracked file's content changes in the rewrite itself, and this Change does not run it. The
  shared ETHOS product carries it out, after this Change lands on `dev`.
- Clones made before the rewrite diverge from both Forges afterwards and must be cloned again or
  reset.
- Out of scope: running the rewrite, writing the old-to-new commit map, and editing the film
  repositories that pin the `v8.0.0` commit `b9da15d3` by full id. The requirement makes the
  rewrite's publication wait for those pins and the next edition wait for the map; a later Change
  tracks the map and checks the result.
