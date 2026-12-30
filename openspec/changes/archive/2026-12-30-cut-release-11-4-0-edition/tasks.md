## 1. Cut

- [x] 1.1 Move the `Unreleased` notes under a dated heading. Done when `## [11.4.0] - 2026-12-30`
      stands between `## [Unreleased]` and `### Changed` in `CHANGELOG.md` and no note text changes.
      Met 2026-12-30: `57e5d1da` adds the heading and a blank line to `CHANGELOG.md` and changes
      no other line of it.

## 2. Check

- [x] 2.1 Run the repository's check on the lane head. Done when `mise run check` passes on the
      commit it names and `ethos prove --readiness --execute` passes on that head.
      Met 2026-12-30: `mise run check` exit 0 on the evidence head; the readiness run is on this
      head.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`
and `main`, steps 3 to 5 of publishing a release (the tag, the Release and the link gate),
publication to each Forge, and the Lane's retirement.
