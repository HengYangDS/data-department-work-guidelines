## Why

The department work Skill's front-matter description and "When to Use" list do not name
every route the task map offers, so a request that belongs to an uncovered route is less
likely to trigger the Skill. The task map `docs/README.md` has sixteen routes; the Skill's
description and list cover twelve. The uncovered routes are:

- "Establish authority" (`charter.md#two-kinds-of-authority`).
- "Know what a grade expects" (`grow.md#the-professional-sequence`).
- "Decide a promotion" (`grow.md#promotion`).
- "Set a hiring bar" (`grow.md#hiring`).

The description also omits diagnosis, which the "When to Use" first bullet names ("a
diagnosis"). No Skill file has changed since 2026-12-01 except the licence line and the
rewrap; the gap comes from the 2026-12-01 widening and the 60-word fit.

## What Changes

- `.agents/skills/data-department-work/SKILL.md`:
  - Rewrite the front-matter description so it stays within the `skills` gate's 60-word
    limit, starts with `Use when`, and names authority, diagnosis, grade or hiring bar and
    promotion alongside the routes it already named.
  - Add the uncovered routes to the "When to Use" list.
- `.agents/skills/data-department-work/package.toml`: update `expected_digest` to the new
  package digest the `skills` gate reports.
- Record the change under `Unreleased` in `CHANGELOG.md`.

**BREAKING**: none. No requirement, gate or profile section changes.

Out of scope: changing the task map routes; adding triggers for maintenance of this
repository; adding a second Skill or a `references/` directory.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `.openspec.yaml` sets `skip_specs: true`. Searched `openspec/specs/*/spec.md` for
"Skill", "trigger" and "description"; the guidance-discovery requirement "Reading needs no
installation and the Skill only routes" states that the Skill routes to the task map and
states no rule, which this edit keeps. No requirement names the description or its
triggers.

## Work duties

None. No duty of a member or an Agent changes; the Skill states no rule.

## Impact

`.agents/skills/data-department-work/SKILL.md`,
`.agents/skills/data-department-work/package.toml`, `CHANGELOG.md`.
