# Tasks: record-macos-only-ci

## 1. Record the decision

- [x] 1.1 Write `docs/decisions/dr-0009-ci-runs-only-on-macos.md` in the record form. Met when
      the front matter holds the keys in order with `current_owner`, the body holds the five
      sections in order, and every figure and quotation matches its source. Met 2026-12-18: the
      record passes the docs-registry check on `00d1209d`, and the review's source checks are
      answered there (`build/evidence/record-macos-only-ci/review-1.md`).
- [x] 1.2 List DR-0009 in `docs/decisions/README.md` and record it under `Unreleased > Added`
      in `CHANGELOG.md`. Met when the table has one new row, the Changelog has one new entry,
      and no other line of either file changes. Met 2026-12-18: both hold in `00d1209d` (the
      diff from `80e6e9d2` adds one padded row and one `### Added` entry, and changes no other
      line of either file).

## 2. Review and check

- [x] 2.1 Review the Change independently, read-only, and answer every finding in the Change
      or in `design.md`. Met when the findings and their answers are recorded with the
      reviewer's report. Met 2026-12-18: a fresh read-only reviewer of `bcc6cc80` reported one
      must-fix, six should-fix and seven nits; each is answered in `00d1209d`
      (`build/evidence/record-macos-only-ci/review-1.md`).
- [x] 2.2 Run the repository's own check (`mise run check`) on the committed head. Met when it
      exits 0 with every gate passing. Met 2026-12-18: on `ced4f73f`, exit 0, format `passed`,
      project `conforming`, host proof `observed`
      (`build/evidence/record-macos-only-ci/check-ced4f73f.out`).

Workflow follow-up, not tasks: the archive, one full proof of the archive head (`ethos prove
--execute --full --change record-macos-only-ci --expect-head OID --json`) as the landing
precondition, landing on `dev`, and the Lane's retirement.
