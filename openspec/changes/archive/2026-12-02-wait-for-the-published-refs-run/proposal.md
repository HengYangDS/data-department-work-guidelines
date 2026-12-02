# Proposal

## Why

`CONTRIBUTING.md` (at `7ca9063d`, lines 96 to 102) tells a maintainer to read a Forge's runs with
`ethos publish --observe-hosted --expect-head OID --json` and to call the Forge delivered when that
Forge's state is `passed`. The observation reads runs by commit, not by ref: installed ETHOS
0.2.0-beta.12 lists them with `gh run list --commit` or `glab ci list --sha`
(`adapters/mutation/publication/hosted_runs.py` lines 29 and 37). Every publication pushes the
proposal branch first and `dev` second, at the same commit, so the proposal branch's run can make
the Forge read `passed` before the `dev` run is listed. It happened on 2026-12-03: at 00:14:41 the
observation of `1cc62bd8` listed only GitHub run 46920008891 (the proposal branch) and read
`passed`, while the `dev` run 46923595267, created at 00:13:59, was queued; it passed at 00:24:50
(`gh run view 46923595267`). The guide's rule would have called GitHub delivered ten minutes early.
The B4b session found it; ETHOS request 15 asks ETHOS to observe by ref.

## What Changes

- "Prove and land" in Contributing: before calling a Forge delivered, find the published ref's own
  run at the head and follow it until it ends; only then does the observation's `passed` count.
- Step 3 of "Publish a release": the same for each branch published there.
- The Changelog records it.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. Searched `openspec/specs` on 2026-12-03 for observe, source job, hosted
and delivered: publication's "An edition is released on a Forge by that Forge's own evidence" asks
that a peer's source jobs at the release-cut commit be observed before its completion is claimed;
this change makes the guide's procedure meet it, and changes no requirement.

## Duties

- **Altered:** none; Contributing binds maintainers, not members' work.

## Impact

- `CONTRIBUTING.md`, `CHANGELOG.md`.
- When ETHOS observes by ref (request 15), the sentence on finding the ref's own run goes.
