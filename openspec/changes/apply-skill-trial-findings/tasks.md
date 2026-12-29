## 1. Fix the ponytail-review defects

- [x] 1.1 In `.agents/skills/README.md` note that `set-source` refuses changed content until
      `--force`, proceed only after the owner confirms, and drop the URL repeated in the prose;
      done when the upgrade sentence carries both and the prose points to the code block. (2026-12-29 on `010b6541`: applied)
- [x] 1.2 In `CONTRIBUTING.md` rewrite line 33 within the 100 width; done when no edited prose
      line exceeds it. (2026-12-29 on `010b6541`: applied)
- [x] 1.3 In `docs/reference/rewrite-map.md` add `id` to the `github_runs` and
      `gitlab_pipelines` field lists; done when each list names `id`. (2026-12-29 on `010b6541`: applied)

## 2. Apply the runbook, clarity and dedupe findings

- [x] 2.1 Rewrite `docs/guides/admit-a-runner.md` as numbered steps with completion evidence;
      done when each step names its action and the closing step names the evidence kept. (2026-12-29 on `010b6541`: applied)
- [x] 2.2 Rewrite `docs/guides/retire-superseded-downloads.md` as numbered steps, add the
      `API_PATH` placeholder and state that removal cannot be undone; done when the steps cover
      inventory, freeze, removal, confirmation, and the guide uses `API_PATH`. (2026-12-29 on `010b6541`: applied)
- [x] 2.3 In `docs/guides/land-and-publish.md` add the `ethos land` and `ethos land --closeout`
      commands and the full publish command in step 1 with placeholders `MAIN` and
      `ACCEPTED_HEAD`, move the cancelled-run rerun note to step 4, remove the em dash, rewrite
      the manual-push sentence and complete the closing sentence; done when each edit is present. (2026-12-29 on `010b6541`: applied)
- [x] 2.4 In `docs/guides/publish-a-release.md` add the tag irreversibility note and point the
      proposal-ref retirement at `land-and-publish.md` step 5; done when no retire command is
      repeated in step 5. (2026-12-29 on `010b6541`: applied)
- [x] 2.5 In `docs/guides/README.md` add the `MAIN`, `ACCEPTED_HEAD` and `API_PATH` identifiers
      and the new guide's bullet; done when both edits are present. (2026-12-29 on `010b6541`: applied)
- [x] 2.6 In `CONTRIBUTING.md` split step 4 into paragraphs, add version checks to Set up,
      replace "a topic of its own", remove the repeated runner links, fix the stray line break
      before "The publication requirement", and link the new guide; done when each edit is
      present. (2026-12-29 on `010b6541`: applied)

## 3. Add the review guide and record the change

- [x] 3.1 Write `docs/guides/review-and-improve.md`; done when it states the cycle's steps and
      its stop condition. (2026-12-29 on `010b6541`: applied)
- [x] 3.2 Add the `Unreleased` Changelog entries; done when one entry names the new guide and one
      names the fixes. (2026-12-29 on `010b6541`: applied)
- [x] 3.3 Check the repository; done when `mise run check` passes and
      `ethos prove --readiness --execute` passes on the lane head. (2026-12-29: `mise run check` exit 0; readiness run on the evidence head.) (2026-12-29 on `010b6541`: applied)

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
