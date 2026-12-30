## Why

The 2026-12-30 diagnosis found three gaps outside the content work: no tracked list of the projects
that cite a release (recent releases left `ddwg-film` and `architecture-publications` on an earlier
tag and the installed Skill on an older copy), all ETHOS requests and interim local holds kept in an
untracked log, and evidence written in a lane requiring a manual copy after retirement. The owner
asked for all three in this round.

## What Changes

- `docs/reference/consumers.md` names the projects known to cite a release, where each pin lives
  and what was last observed; `docs/guides/publish-a-release.md` step 5 makes the consumer and
  Skill propagation part of the release.
- `docs/reference/ethos-requests.md` records the open ETHOS requests, the local hold each one
  leaves, and its exit; ETHOS's team plan stays the statement of record.
- `docs/guides/land-and-publish.md` step 1 states that evidence is written to the main checkout's
  `build/evidence/CHANGE/` from the start.
- `docs/reference/README.md` lists both new pages.
- No specification or duty changes.

**BREAKING**: none.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None (`skip_specs: true`).

## Work duties

None; the pages record facts and procedure, and the topics keep their rules.

## Impact

`docs/reference/consumers.md`, `docs/reference/ethos-requests.md`, `docs/reference/README.md`,
`docs/guides/publish-a-release.md`, `docs/guides/land-and-publish.md`, `CHANGELOG.md`.
