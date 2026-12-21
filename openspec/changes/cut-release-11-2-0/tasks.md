## 1. Prepare

- [x] 1.1 Determine the increment from the public surface and record its basis. Done when
      `proposal.md` names the `Unreleased` entries and both it and `design.md` name the minor
      increment and the requirement it rests on. Met 2026-12-21 (commit `d15d5b3c`):
      `proposal.md` and `design.md` state the entries, requirement and minor increment.
- [x] 1.2 Set `VERSION` to 11.2.0. Done when `cat VERSION` reads `11.2.0`. Met 2026-12-21:
      `cat VERSION` reads `11.2.0` (commit `ed01fd06`).

## 2. Review and check

- [x] 2.1 Review the Change independently, read-only, and answer every finding in code or in
      `design.md`. Done when the findings and their answers are recorded with the reviewer's
      report. Met 2026-12-21: a fresh read-only reviewer of `ed01fd06` found 1 must-fix, 2
      should-fix and 3 nits; all are answered in `7d8356a1`
      (`build/evidence/cut-release-11-2-0/review-1.md`).
- [x] 2.2 Run the repository's check on the lane head under one host ticket. Done when
      `mise run check` passes on the commit it names. Met 2026-12-21: format, project and the
      five fast gates passed on `7d8356a1`; the check tail `ethos prove --host --execute` passed
      under host ticket `01797816271567655000-58293-e0191457aa00eb9f.json` (admitted 09:24:31,
      released exit 0 at 09:24:37, 9 gates; `build/evidence/cut-release-11-2-0/ticket-1-check.log`).

Workflow follow-up, not tasks: the archive, one full proof of the archive head (`ethos prove
--execute --full`), landing on `dev`, steps 3 to 5 of publishing a release (the cut, the tag, the
Release and the link gate), publication to each Forge, and the Lane's retirement.
