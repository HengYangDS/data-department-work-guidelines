## 1. Rework the Skill

- [x] 1.1 Rewrite `SKILL.md`'s description and "When to Use" as categories, add
      `references/reading-a-release.md`, include it in `package.toml` and set the new digest.
      Done when the `skills` gate passes on the committed head.
      Met 2026-12-30: `0b2b4953` sets the 58-word description, the reference and digest
      `sha256:88117f1a…`; `mise run check` passed on it.
- [x] 1.2 Fix `.agents/skills/README.md`'s upgrade and digest commands and record the trigger
      evaluation. Done when the commands match the installed CLI and the evaluation table is in
      `build/evidence/skills-eval/`.
      Met 2026-12-30: same commit; the commands match the installed CLI and
      `build/evidence/skills-eval/trigger-eval.md` holds the 18-row table.

## 2. Check

- [x] 2.1 Run `mise run check` and `ethos prove --readiness --execute` on the heads. Done when
      both pass.
      Met 2026-12-30: `mise run check` exit 0 on `0b2b4953`; the readiness run is on the evidence head.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
