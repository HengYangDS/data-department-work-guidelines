## 1. Apply the remaining opportunities

- [x] 1.1 In `docs/decisions/README.md` state that the tag in the ETHOS
      docs-registry link is the ETHOS pin in `.config/mise/config.toml`; done
      when the sentence names the configuration file. (2026-12-29 on `6feb5b59`:
      the sentence names the Mise configuration and says to move both together.)
- [x] 1.2 In `docs/guides/README.md` add the same-edit rule for a new
      placeholder; done when the Identifiers paragraph states it. (2026-12-29 on
      `6feb5b59`: the paragraph states the same-edit rule.)
- [x] 1.3 In `system/gates.toml` point the `skills` expiry comment at
      `openspec/specs/verification/spec.md`; done when the comment no longer
      restates the condition. (2026-12-29 on `6feb5b59`: the comment names the
      verification spec and says both proof sets list the gate while it holds.)
- [x] 1.4 Add the `Unreleased` Changelog entry; done when the `### Changed`
      entry sits under `## [Unreleased]`. (2026-12-29 on `6feb5b59`: the entry
      is first under `### Changed`.)
- [x] 1.5 Check the repository; done when `mise run check` passes and
      `ethos prove --readiness --execute` passes on the lane head. (2026-12-29 on
      `6feb5b59`: `mise run check` exit 0 after fixing Vale words and two
      relative links; readiness pass, no gaps.)

Workflow follow-up, not tasks: archive, one full proof of the archive head,
landing on `dev`, publication to the forges, and the Lane's retirement.
