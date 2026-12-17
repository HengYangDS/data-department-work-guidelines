## 1. Cut

- [x] 1.1 Move the `Unreleased` notes under a dated heading. Done when `## [11.1.0] - 2026-12-17`
      stands between `## [Unreleased]` and `### Added` in `CHANGELOG.md` and no note text changes.
      Met 2026-12-17: commit `7be55bbb` adds only that heading (`git show --stat 7be55bbb`).

## 2. Check

- [x] 2.1 Run the repository's check on the lane head under one host ticket. Done when
      `mise run check` passes on the commit it names. Met 2026-12-17: on `e98fe1bf`,
      `ethos lane format --check` passed and `ethos prove --host --execute --full` passed nine gates
      (observed) under host ticket `01797497329040811000-21344-2f5874391929f3ed.json`, released
      16:50:14 (`build/evidence/cut-release-11-1-0/check-cut-ticket.out`).

Workflow follow-up, not tasks: the archive, one full proof of the archive head, landing on `dev`,
steps 3 to 5 of publishing a release (the cut, the tag, the Release and the link gate), publication
to each Forge, and the Lane's retirement.
