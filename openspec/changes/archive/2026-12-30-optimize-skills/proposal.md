## Why

The owner asked on 2026-12-30 to optimize the repository's Skill against industry best practice,
because one `SKILL.md` is thin. The diagnosis found the description and "When to Use" hand-mirror
the task map at the 60-word gate ceiling (already drifted), procedure that does not fit there has
nowhere to live, the tag-reading ladder and a worked example are missing, and the README's upgrade
and digest commands do not work as written.

## What Changes

- `SKILL.md` keeps a 58-word category description, drops the route mirror, and points to one
  reference file for procedure.
- `references/reading-a-release.md` adds the tag ladder (SemVer, `git fetch --tags`, raw URL,
  rendered page), the stop rule, and a worked example; `package.toml` includes it.
- `.agents/skills/README.md` states the working `set-source` command, the single-gate digest step,
  and the category-versus-route split.
- A trigger evaluation table is recorded under `build/evidence/skills-eval/`.
- No rule, threshold or permission is added to the Skill; the topics stay the source of truth.

**BREAKING**: none.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None (`skip_specs: true`).

## Work duties

None; the Skill continues to state no rule.

## Impact

`.agents/skills/data-department-work/SKILL.md`, its `package.toml` and new `references/`,
`.agents/skills/README.md`, `CHANGELOG.md`.
