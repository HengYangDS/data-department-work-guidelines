# Tasks: drop-unused-gitattributes-binary

## 1. Remove the unused overrides

- [x] 1.1 Remove the comment and the twelve `binary` lines from `.gitattributes`. Met when the
      file holds only `* text=auto eol=lf` and the diff touches no other line of it. Met
      2026-12-20: `.gitattributes` is the one line at `90b8fa61`, and the diff from `2151d992`
      removes 14 lines from that file and changes no other line of it.
- [x] 1.2 Record the removal under `Unreleased > Changed` in `CHANGELOG.md`. Met when one new
      entry appears under that heading and no other line of the file changes. Met 2026-12-20:
      `90b8fa61` adds one four-line entry under `Unreleased > Changed` and changes no other line
      of the file.

## 2. Review and check

- [x] 2.1 Review the Change independently, read-only, and answer every finding in the Change or
      in `design.md`. Met when the findings and their answers are recorded with the reviewer's
      report in `build/evidence/drop-unused-gitattributes-binary/review-1.md`. Met 2026-12-20: a
      fresh read-only reviewer of `e99a7443` reported one must-fix, two should-fix and six nits;
      each is answered in the commit that follows `e99a7443`.
- [x] 2.2 Run the repository's own check (`mise run check`) on the committed head. Met when it
      exits 0 with every gate passing. Met 2026-12-20: on `24a84229`, exit 0, format `passed`,
      project `conforming`, host proof `observed`
      (`build/evidence/drop-unused-gitattributes-binary/check-24a84229.out`).

Workflow follow-up, not tasks: the archive, one full proof of the archive head
(`ethos prove --execute --full --change drop-unused-gitattributes-binary --expect-head OID
--json`) as the landing precondition, landing on `dev`, and the Lane's retirement.
