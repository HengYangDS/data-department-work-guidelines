## 1. Cut

- [ ] 1.1 Move the `Unreleased` notes under a dated heading. Done when `## [11.1.0] - 2026-12-17`
      stands between `## [Unreleased]` and `### Added` in `CHANGELOG.md` and no note text changes.

## 2. Check

- [ ] 2.1 Run the repository's check on the lane head under one host ticket. Done when
      `mise run check` passes on the commit it names.

Workflow follow-up, not tasks: the archive, one full proof of the archive head, landing on `dev`,
steps 3 to 5 of publishing a release (the cut, the tag, the Release and the link gate), publication
to each Forge, and the Lane's retirement.
