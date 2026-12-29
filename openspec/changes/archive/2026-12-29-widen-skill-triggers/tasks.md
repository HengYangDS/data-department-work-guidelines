## 1. Widen the Skill triggers

- [x] 1.1 Rewrite the front-matter description in
      `.agents/skills/data-department-work/SKILL.md` so it names authority, diagnosis, a
      grade or hiring bar and promotion within the 60-word limit; done when the description
      starts with `Use when`, is 60 words or fewer, and names every task map route group.
      (2026-12-29 on `5534a633`: description 60 words, naming authority, diagnosis, grade or
      hiring bar and promotion; `skills` gate passed.)
- [x] 1.2 Add the missing routes to the "When to Use" list in the same file; done when
      authority, grade expectations, promotion and the hiring bar each appear in a bullet.
      (2026-12-29 on `5534a633`: "Establishing who may act…" added; coaching bullet names
      promotion, grade and hiring bar.)
- [x] 1.3 Copy the `digest` that the `skills` gate reports into
      `.agents/skills/data-department-work/package.toml`; done when the gate passes with
      the new digest. (2026-12-29 on `5534a633`: `sha256:21d412ac…`; `skills` gate pass.)
- [x] 1.4 Add the `Unreleased` Changelog entry; done when the `### Changed` entry sits under
      `## [Unreleased]`. (2026-12-29 on `5534a633`: the entry is first under `### Changed`.)
- [x] 1.5 Check the repository; done when `mise run check` passes and
      `ethos prove --readiness --execute` passes on the lane head. (2026-12-29 on `5534a633`:
      `mise run check` exit 0, five pass verdicts; readiness pass, no gaps.)

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on
`dev`, publication to the forges, and the Lane's retirement.
