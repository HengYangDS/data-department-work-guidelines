## 1. Cut

- [ ] 1.1 Move the `Unreleased` notes under a dated heading. Done when `## [11.4.0] - 2026-12-30`
      stands between `## [Unreleased]` and `### Changed` in `CHANGELOG.md` and no note text changes.

## 2. Check

- [ ] 2.1 Run the repository's check on the lane head. Done when `mise run check` passes on the
      commit it names and `ethos prove --readiness --execute` passes on that head.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`
and `main`, steps 3 to 5 of publishing a release (the tag, the Release and the link gate),
publication to each Forge, and the Lane's retirement.
