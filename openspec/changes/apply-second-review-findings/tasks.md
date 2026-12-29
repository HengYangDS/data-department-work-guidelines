## 1. Fix the commands and definitions

- [x] 1.1 In `docs/guides/README.md` define `DIGEST` as the receipt's `sha256`
      field including its `sha256:` prefix; done when the redefinition is in the
      Identifiers list. (2026-12-29 on `73bc14c5`: `DIGEST` is its `sha256` field
      including the `sha256:` prefix.)
- [x] 1.2 In `docs/guides/land-and-publish.md` pass `--receipt-sha256 DIGEST`
      and `--expect-head OID` in the retire apply command, and describe
      `ethos lane repair-signature --corrections PATH --expect-head OID --json`
      as a preview whose returned command applies; done when both lines match
      the installed help. (2026-12-29 on `73bc14c5`: both lines rewritten against
      the installed `--help` and `repair.py` preconditions.)
- [x] 1.3 In `docs/guides/publish-a-release.md` step 5 name the Release view
      command and the Work Lane and proposal-ref retirement previews; done when
      each sentence names a command. (2026-12-29 on `73bc14c5`: step 5 names
      `gh release view`/`glab release view`, `ethos lane retire landed` and
      `ethos publish --retire`.)
- [x] 1.4 In `docs/guides/retire-superseded-downloads.md` name the Forge API
      tools and state what is never removed; done when no sentence conflicts
      with the page's purpose. (2026-12-29 on `73bc14c5`: `gh api -X DELETE` /
      `glab api -X DELETE` named; "never remove a signed tag, a Release's notes,
      or the bytes of a download that stays".)

## 2. Route facts to their owners

- [x] 2.1 In `CONTRIBUTING.md` name the Git trust anchor key, replace the
      restated `skills` expiry condition and publish invariants with links, and
      link the new runner guide; in `system/gates.toml` name the release guide
      as the owner of the link check; done when none restates an owned rule.
      (2026-12-29 on `73bc14c5`: `gpg.ssh.allowedSignersFile` named; expiry and
      invariants link their owners; gate comment names the release guide.)
- [x] 2.2 Move runner admission to `docs/guides/admit-a-runner.md`, list it in
      `docs/guides/README.md`, and keep the heading route in CONTRIBUTING; done
      when the guide carries the admission sentences and the index lists it.
      (2026-12-29 on `73bc14c5`: new guide with the admission text; listed;
      CONTRIBUTING links it.)

## 3. Skill, map and Changelog

- [x] 3.1 In `.agents/skills/README.md` fix `expected_digest`, the upgrade step
      (`skills set-source`), links versus copies, full command names and the
      task-map mirror note; done when all five read as the tool behaves.
      (2026-12-29 on `73bc14c5`: all five rewritten.)
- [x] 3.2 In `.agents/skills/data-department-work/SKILL.md` add "a practice
      improved" within 60 words and copy the `skills` gate digest into
      `package.toml`; done when the gate passes with the new digest. (2026-12-29
      on `73bc14c5`: description 60 words; digest
      `sha256:429b47f8…`; `mise run check` passed.)
- [x] 3.3 In `docs/reference/rewrite-map.md` add `verdict`, explain non-tag
      refs and describe each `old-projects.json` list by its actual fields; done
      when every field the JSON holds is described or visibly named. (2026-12-29
      on `73bc14c5`: `verdict` row added; non-tag refs explained; four lists
      described by their fields.)
- [x] 3.4 Add the `Unreleased` Changelog entry; done when the `### Changed`
      entry sits under `## [Unreleased]`. (2026-12-29 on `73bc14c5`: the entry
      is first under `### Changed`.)
- [x] 3.5 Check the repository; done when `mise run check` passes and
      `ethos prove --readiness --execute` passes on the lane head. (2026-12-29 on
      `73bc14c5`: `mise run check` exit 0; readiness pass, no gaps.)

Workflow follow-up, not tasks: archive, one full proof of the archive head,
landing on `dev`, publication to the forges, and the Lane's retirement.
