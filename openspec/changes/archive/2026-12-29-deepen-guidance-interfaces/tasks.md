## 1. The five deep-module edits

- [x] 1.1 CONTRIBUTING step 4: replace the paraphrased restatement clause with a link to
      communication, move the Skill `digest` procedure to `.agents/skills/README.md` and leave a
      route to it; done when step 4 keeps only rules it owns and the skills README states the
      digest procedure. (2026-12-29 on `0ffbd94e`: step 4 links communication and routes the
      digest step to the skills README, which states it.)
- [x] 1.2 DR-0005: reduce the Decision to the decision and a pointer to
      `openspec/config.yaml`; done when no closure rule text stays in DR-0005 and the pointer
      names the owner. (2026-12-29 on `0ffbd94e`: the Decision cites `openspec/config.yaml`
      `rules.tasks` and `rules.specs`; no outcome list or mark text stays.)
- [x] 1.3 `docs/README.md` "Maintain This Repository" and `README.md`: replace the restated
      rules with routes to their owners and remove the duplicate evidence-bounded sentence; done
      when the map routes only and `README.md` carries no duplicate sentence. (2026-12-29 on
      `0ffbd94e`: the map routes to practice admission and the evidence-bounded use claim; the
      `README.md` sentence is gone.)
- [x] 1.4 CONTRIBUTING Check: name the `skills` gate and its expiry condition from
      `system/gates.toml` and the action when the installed product selects the paths itself;
      done when the bullet names the gate, the condition's place and the action. (2026-12-29 on
      `0ffbd94e`: the Check bullet names the `skills` gate, the `[proof_sets]` condition and
      the removal action.)
- [x] 1.5 `docs/guides/README.md`: add `## Identifiers` defining `OID`, `PEER`, `CHANGE_ID`,
      `LANE`, `BRANCH`, `ACCEPTED`, `RELEASE`, `OWNER/REPO`, `GITLAB_REPOSITORY_URL` and
      `RELEASE_NOTES_FILE`; point CONTRIBUTING Check and publish-a-release.md to it; done when
      each placeholder is defined in one place and the links resolve. (2026-12-29 on
      `0ffbd94e`: the guides index defines all ten; CONTRIBUTING Check and publish-a-release
      point there; `markdown-links` passed.)
- [x] 1.6 Add the `Unreleased` Changelog entry that records the five edits; done when the
      entry exists under `Unreleased`. (2026-12-29 on `0ffbd94e`: the `### Changed` entry sits
      under `## [Unreleased]`.)
- [x] 1.7 Check the repository; done when `mise run check` passes and
      `ethos prove --readiness --execute` passes on the lane head. (2026-12-29 on lane head
      `0ffbd94e`: `mise run check` exited 0 with five pass verdicts and no block; the readiness
      run passed with no gaps.)

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
