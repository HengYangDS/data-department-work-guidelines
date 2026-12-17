## 1. Prepare

- [x] 1.1 Determine the increment from the public surface and record its basis. Done when
      `proposal.md` names the `Unreleased` entries and both it and `design.md` name the minor
      increment and the requirement it rests on. Met 2026-12-17 (commit `c4dbcfff`): `proposal.md`
      and `design.md` state the entries, requirement and minor increment.
- [x] 1.2 Set `VERSION` to 11.1.0. Done when `cat VERSION` reads `11.1.0`. Met 2026-12-17:
      `cat VERSION` reads `11.1.0` (commit `d59a24c2`).

## 2. Review and check

- [x] 2.1 Review the Change independently, read-only, and answer every finding in code or in
      `design.md`. Done when the findings and their answers are recorded with the reviewer's
      report. Met 2026-12-17: a fresh read-only reviewer of `d854c634` found 2 must-fix, 4
      should-fix and 2 nits; all are answered in `d6f077d2`
      (`build/evidence/cut-release-11-1-0/review-1.md`).
- [x] 2.2 Run the repository's check on the lane head under one host ticket. Done when
      `mise run check` passes on the commit it names. Met 2026-12-17: it passed on `b2d50a15`
      under host ticket `01797493167637745000-90921-f41e0b7abf1b6519.json` (admitted 15:41:02,
      released exit 0 at 15:41:16; `build/evidence/cut-release-11-1-0/ticket-1-check.log`).

Workflow follow-up, not tasks: the archive, one full proof of the archive head (`ethos prove
--execute --full`), landing on `dev`, steps 3 to 5 of publishing a release (the cut, the tag, the
Release and the link gate), publication to each Forge, and the Lane's retirement.
