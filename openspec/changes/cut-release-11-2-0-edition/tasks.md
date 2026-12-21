## 1. Cut

- [x] 1.1 Move the `Unreleased` notes under a dated heading. Done when `## [11.2.0] - 2026-12-21`
      stands between `## [Unreleased]` and `### Added` in `CHANGELOG.md` and no note text changes.
      Met 2026-12-21: `git show 8d4b4263` shows `CHANGELOG.md` gains that heading and a blank
      line and nothing else changes.

## 2. Check

- [x] 2.1 Review the Change independently, read-only, and answer every finding in code or in
      `design.md`. Done when the findings and their answers are recorded with the reviewer's
      report. Met 2026-12-21: a fresh read-only reviewer of `ef997bbc..c8d4a171` found no Must or
      Should finding and 3 Nits; all are fixed in `7b2d778c`
      (`build/evidence/cut-release-11-2-0/review-edition-1.md`).
- [x] 2.2 Run the repository's check on the lane head under one host ticket. Done when
      `mise run check` passes on the commit it names. Met 2026-12-21: format
      (`format-check-edition-4.json`), project (`project-check-edition2.json`) and the five fast
      gates passed on `7374db01`; the check tail `ethos prove --host --execute --full` passed under
      host ticket `01797819655646660000-11234-7f48ad41592f61e0.json` (admitted 10:28:25, released
      exit 0 at 10:28:36, 9 gates; `build/evidence/cut-release-11-2-0/ticket-4-check-edition.log`).

Workflow follow-up, not tasks: the archive, one full proof of the archive head, landing on `dev`,
steps 3 to 5 of publishing a release (the cut, the tag, the Release and the link gate), publication
to each Forge, and the Lane's retirement.
