## 1. Translation

- [x] 1.1 Translate `docs/decisions/dr-0003-local-rollout-readiness.md` and
      `docs/decisions/dr-0011-repository-governance-adoption.md` into English and rewrite the two
      rows of `docs/decisions/README.md` to the English titles; done when no Chinese remains in
      either record or row except a quoted term named in task 1.3, and `ethos lane format --check`
      passes. (2026-12-28: both records and both rows read in English; a CJK search over the
      three files finds none; `ethos lane format --check` passes.)
- [x] 1.2 Rename the `中文` column heading to `Chinese` in `docs/data.md` and `docs/grow.md`; done
      when both headings read `Chinese` and the tables keep their content unchanged. (2026-12-28:
      both headings read `Chinese`; no other cell of either table changed.)
- [x] 1.3 Add one `Unreleased` Changelog entry recording the translation and listing the kept
      Chinese places; done when the entry names each kept place and `ethos lane format --check`
      passes. (2026-12-28: the first `Unreleased` `Changed` entry names the kept places;
      `ethos lane format --check` passes.)
- [x] 1.4 Check the repository; done when `mise run check` and `ethos prove --readiness --execute`
      pass on the lane head. (2026-12-28 on lane head `102bfbfe`: `mise run check` passed — lane
      format 52 files with 0 changed, lane project conforming, `ethos prove --host --execute`
      pass observed; `ethos prove --readiness --execute` pass observed.)

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
