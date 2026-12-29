## 1. Route the restated facts to their owners

- [x] 1.1 In `openspec/specs/publication/spec.md` replace the enumerated amendment list in
      the requirement "Published history changes only by a recorded exception" with its
      `updated_by` chain of decision records; done when the change is written as a MODIFIED
      requirement delta and `openspec validate --strict` passes. (2026-12-29 on `6c6a106d`:
      the requirement names "its `updated_by` chain of decision records"; `openspec validate
    apply-skill-audit-findings --strict` passed.)
- [x] 1.2 In `docs/guides/publish-a-release.md` replace the four per-record links with the
      DR-0006 link and the requirement link; done when the paragraph names only DR-0006 and
      the requirement. (2026-12-29 on `6c6a106d`: the paragraph links DR-0006, the
      `updated_by` chain and the requirement.)
- [x] 1.3 In `CONTRIBUTING.md` keep the `skills` expiry action and link the gate registry
      and the verification requirement; replace the restated protection sentence in "CI and
      runners" with the publication requirement's anchor; done when neither sentence remains
      restated. (2026-12-29 on `6c6a106d`: the bullet links the registry and the verification
      requirement; the protections sentence links the publication requirement anchor.)
- [x] 1.4 In `docs/guides/land-and-publish.md` link the trust requirement to the publication
      requirement and split the procedure into six numbered stages without changing a
      sentence of the procedure; done when the six stages carry the full text. (2026-12-29 on
      `6c6a106d`: six numbered stages; the trust sentence links the publication requirement.)

## 2. Complete the references

- [x] 2.1 In `docs/guides/README.md` add the six missing placeholders (`WORKTREE`, `PATHS`,
      `ARTIFACT`, `PATH`, `DIGEST`, `RUN_ID`) and state that the list defines the values
      the reader supplies; in `docs/guides/publish-a-release.md` drop the partial
      re-listing; done when every placeholder in a guide or CONTRIBUTING command has a
      bullet. (2026-12-29 on `6c6a106d`: six bullets added under Identifiers; the release
      guide points to that anchor.)
- [x] 2.2 In `docs/reference/rewrite-map.md` drop the counts from the field table and the
      old-projects paragraph; done when the page holds no count that the JSON files carry.
      (2026-12-29 on `6c6a106d`: the counts 1,326, 55, 349, 8, 301 and 7 are gone.)
- [x] 2.3 In `.agents/skills/README.md` add the `skills deploy` line and say that
      `skills install` alone deploys nothing; done when the code block shows both commands.
      (2026-12-29 on `6c6a106d`: the block shows install and deploy; the paragraph says
      install deploys nothing.)

## 3. Check and record

- [x] 3.1 Add the `Unreleased` Changelog entry; done when the `### Changed` entry sits under
      `## [Unreleased]`. (2026-12-29 on `6c6a106d`: the entry is first under `### Changed`.)
- [x] 3.2 Check the repository; done when `mise run check` passes and
      `ethos prove --readiness --execute` passes on the lane head. (2026-12-29 on `6c6a106d`:
      `mise run check` exit 0; readiness pass, no gaps.)

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on
`dev`, publication to the forges, and the Lane's retirement.
