## 1. Cut

- [x] 1.1 Move the `Unreleased` notes under a dated heading. Done when `## [11.2.0] - 2026-12-21`
      stands between `## [Unreleased]` and `### Added` in `CHANGELOG.md` and no note text changes.
      Met 2026-12-21: `git show 8d4b4263` shows `CHANGELOG.md` gains that heading and a blank
      line and nothing else changes.

## 2. Check

- [ ] 2.1 Review the Change independently, read-only, and answer every finding in code or in
      `design.md`. Done when the findings and their answers are recorded with the reviewer's
      report.
- [ ] 2.2 Run the repository's check on the lane head under one host ticket. Done when
      `mise run check` passes on the commit it names.

Workflow follow-up, not tasks: the archive, one full proof of the archive head, landing on `dev`,
steps 3 to 5 of publishing a release (the cut, the tag, the Release and the link gate), publication
to each Forge, and the Lane's retirement.
