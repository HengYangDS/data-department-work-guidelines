## 1. Widen the Skill triggers

- [ ] 1.1 Rewrite the front-matter description in
      `.agents/skills/data-department-work/SKILL.md` so it names authority, diagnosis, a
      grade or hiring bar and promotion within the 60-word limit; done when the description
      starts with `Use when`, is 60 words or fewer, and names every task map route group.
- [ ] 1.2 Add the missing routes to the "When to Use" list in the same file; done when
      authority, grade expectations, promotion and the hiring bar each appear in a bullet.
- [ ] 1.3 Copy the `digest` that the `skills` gate reports into
      `.agents/skills/data-department-work/package.toml`; done when the gate passes with
      the new digest.
- [ ] 1.4 Add the `Unreleased` Changelog entry; done when the `### Changed` entry sits under
      `## [Unreleased]`.
- [ ] 1.5 Check the repository; done when `mise run check` passes and
      `ethos prove --readiness --execute` passes on the lane head.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on
`dev`, publication to the forges, and the Lane's retirement.
