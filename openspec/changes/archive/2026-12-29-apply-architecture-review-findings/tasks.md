## 1. State the guides' reader contract

- [x] 1.1 In `docs/guides/README.md` add the reader-contract paragraph; done when it names who
      runs a guide, what must already hold and the state that ends it. (2026-12-30 on `c918e524`: applied)
- [x] 1.2 Edit the openings of the five guides to name the missing parts; done when each opening
      states who and when, the precondition and the end state. (2026-12-30 on `c918e524`: applied)

## 2. Own the observation wording and the Changelog rule

- [x] 2.1 In `publish-a-release.md` step 3 refer to `land-and-publish.md` step 4 for the
      observation; done when it no longer repeats `ethos publish --observe-hosted`. (2026-12-30 on `c918e524`: applied)
- [x] 2.2 In `CONTRIBUTING.md` step 5 add the outcome-once rule; done when it names the Change
      as the owner of the enumeration. (2026-12-30 on `c918e524`: applied)

## 3. Move the field contract into the JSON files

- [x] 3.1 Add a `fields` object to `docs/reference/rewrite-map.json` and
      `docs/reference/old-projects.json`; done when each key's meaning is in the JSON. (2026-12-30 on `c918e524`: applied)
- [x] 3.2 Drop the field table and field lists from `docs/reference/rewrite-map.md`, keeping the
      resolution procedure and the boundary; done when the page points to `fields`. (2026-12-30 on `c918e524`: applied)
- [x] 3.3 Add the `Unreleased` Changelog entry; done when it is one outcome sentence naming the
      Change. (2026-12-30 on `c918e524`: applied)

## 4. Check

- [x] 4.1 Check the repository; done when `mise run check` passes and
      `ethos prove --readiness --execute` passes on the lane head. (2026-12-30: `mise run check` exit 0; readiness run on the evidence head.)

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
