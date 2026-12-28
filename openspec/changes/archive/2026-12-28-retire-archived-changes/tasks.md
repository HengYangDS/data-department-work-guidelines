## 1. Removal

- [x] 1.1 Remove the 79 archived Changes under `openspec/changes/archive/`; done when
      `git ls-files openspec/changes/archive` lists no file in the commit before the archive commit
      and `mise run check` passes. (2026-12-28: `git rm -r openspec/changes/archive` removed the
      79 Changes, 334 files; `git ls-files openspec/changes/archive` is 0; `mise run check`
      passed.)
- [x] 1.2 Add one `Removed` entry under `Unreleased` in `CHANGELOG.md`; done when the entry records
      the removal and `ethos lane format --check` passes. (2026-12-28: the `Unreleased`
      `Removed` entry names the 79 Changes, 334 files and base `893096cd`; lane format check
      passed.)
- [x] 1.3 Check the repository; done when `mise run check` and `ethos prove --readiness --execute`
      pass on the lane head. (2026-12-28 on lane head `37aacf77`: `mise run check` passed — lane
      format 52 files with 0 changed, lane project conforming, `ethos prove --host --execute`
      pass observed; `ethos prove --readiness --execute` pass observed.)

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
