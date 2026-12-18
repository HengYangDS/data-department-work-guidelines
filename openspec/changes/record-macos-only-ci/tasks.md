# Tasks: record-macos-only-ci

## 1. Record the decision

- [ ] 1.1 Write `docs/decisions/dr-0009-ci-runs-only-on-macos.md` in the record form. Met when
      the front matter holds the keys in order with `current_owner`, the body holds the five
      sections in order, and every figure and quotation matches its source.
- [ ] 1.2 List DR-0009 in `docs/decisions/README.md` and record it under `Unreleased > Added`
      in `CHANGELOG.md`. Met when the table has one new row, the Changelog has one new entry,
      and no other line of either file changes.

## 2. Review and check

- [ ] 2.1 Review the Change independently, read-only, and answer every finding in the Change
      or in `design.md`. Met when the findings and their answers are recorded with the
      reviewer's report.
- [ ] 2.2 Run the repository's own check (`mise run check`) on the committed head. Met when it
      exits 0 with every gate passing.

Workflow follow-up, not tasks: the archive, one full proof of the archive head (`ethos prove
--execute --full --change record-macos-only-ci --expect-head OID --json`) as the landing
precondition, landing on `dev`, and the Lane's retirement.
