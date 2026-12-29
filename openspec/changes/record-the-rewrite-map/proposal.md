## Why

The rewrite DR-0006 records was applied on 2026-12-28 (1,326 commits and 55 tag objects; the
authorizing Change `remove-generated-line-from-history` applied it at `8ebe79c3` and the rebuilt
history is on both Forges since 14:31 that day). DR-0006, as DR-0010 and DR-0013 amend it,
requires the accepted branch to track, before the next edition is released, a map from each
replaced commit and each recreated tag object to its counterpart and, beside it, a list of the
old Forge projects' runs or pipelines and their pull or merge requests, each with its number,
its commit, its date and the result of every attempt, and with no private peer identity. The
data exists (`build/evidence/dr0024-rewrite-prep/commit-map.json` from the 2026-12-26 ETHOS
attestation output, and `forge-recreate-20261226/old-projects-last-list.json` read on
2026-12-26), but no tracked file carries it. The authorizing Change's workflow follow-up and
`follow-up-plan.md` leave the commit map, the recreated tags' CI and the Changelog entry to the
Change that follows the rewrite.

## What Changes

- Add `docs/reference/rewrite-map.json`: the replacement map ETHOS's attestation records, with
  the 1,326 commit pairs, the 55 tag-object pairs and the moved refs, and its provenance
  (attestation id, subject, issue time, source).
- Add `docs/reference/old-projects.json`: the list of the old projects' records — 349 GitHub
  runs, 8 GitHub pull requests, 301 GitLab pipelines and 7 GitLab merge requests — each with its
  number, commit, date and the result of every attempt, and no private peer identity.
- Add `docs/reference/rewrite-map.md` (role reference) that names both files, their fields, the
  source of the data and how a citation of a replaced id resolves; add `docs/reference/README.md`
  as the index of that directory and link it from the task map.
- Record the applied rewrite and this Change's map and list under `Unreleased` in `CHANGELOG.md`.

**BREAKING**: none. No requirement, gate or profile section changes.

Out of scope: moving the pins in `ddwg-film` and `architecture-publications` (their own sessions
own them), deleting the originals copy, and any later rewrite.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. The three specifications state no requirement about where the map is kept; the obligation
sits in the decision records this Change obeys. `.openspec.yaml` sets `skip_specs: true`.
Searched `openspec/specs/*/spec.md` for "map", "list", "accepted branch" and "replaced commit".

## Work duties

None. No duty of a member or an Agent changes.

## Impact

`docs/reference/README.md`, `docs/reference/rewrite-map.md`, `docs/reference/rewrite-map.json`,
`docs/reference/old-projects.json`, `docs/README.md`, `CHANGELOG.md`.
