## 1. Rework the Skill

- [ ] 1.1 Rewrite `SKILL.md`'s description and "When to Use" as categories, add
      `references/reading-a-release.md`, include it in `package.toml` and set the new digest.
      Done when the `skills` gate passes on the committed head.
- [ ] 1.2 Fix `.agents/skills/README.md`'s upgrade and digest commands and record the trigger
      evaluation. Done when the commands match the installed CLI and the evaluation table is in
      `build/evidence/skills-eval/`.

## 2. Check

- [ ] 2.1 Run `mise run check` and `ethos prove --readiness --execute` on the heads. Done when
      both pass.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
