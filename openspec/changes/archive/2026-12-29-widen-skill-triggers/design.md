# Design

## Context

The improve-skill procedure was applied to the repository's Skill package on 2026-12-29.
The baseline read: `package.toml` matches the Skill digest the `skills` gate computes
(`sha256:93a8c085…`); the description is 59 of 60 words; the Skill has 50 lines and five
workflow steps. The `skills` gate passed on `964f3355`. Comparing the task map's sixteen
routes (`docs/README.md` at `964f3355`) with the Skill's description and "When to Use"
list found four routes without a trigger: authority, grade expectations, promotion and
the hiring bar. The description also lacks diagnosis, which the list names.

## Goals / Non-Goals

**Goals:**

- Every task map route has a trigger phrase in the description or the "When to Use" list.
- The description still starts with `Use when` and stays within 60 words.

**Non-Goals:**

- Editing the task map or any topic.
- Changing the Skill's workflow, Evidence or Trust Boundary sections.
- Restoring the stale Skills Manager copy on this host; that is installation state, not
  source.

## Decisions

### 1. The description names the uncovered routes within the gate's limit

The 60-word limit is enforced by the installed `skills` gate
(`SKILL_DESCRIPTION_WORD_LIMIT = 60`, `_frontmatter_gaps`). To add authority, diagnosis,
grade/hiring bar and promotion, the description drops "risk" from "escalation" and
"written", and shortens "an Agent's delegation and stop conditions checked" to "an
Agent's delegation checked". The owner of the routes stays the task map; the description
only names them.

### 2. The "When to Use" list gains the missing routes

The list gains "Setting who may act, or what a grade, hiring bar, or promotion expects."
and widens its coaching bullet to promotion. The list stays seven to eight bullets, inside
the Skill's 50 lines.

### 3. The digest follows the edit

`package.toml` `expected_digest` is copied from the `skills` gate report, as
`.agents/skills/README.md` states.

## Risks / Trade-offs

- Trigger breadth: naming authority, grades, hiring and promotion could widen triggering to
  conversations that only mention a grade or a hiring bar. The description keeps "Data
  Department work" as the subject.
- Word limit: the description sits at the 60-word edge; any later addition needs a trim
  and the `skills` gate reads it.
- Prose: the new text must pass the prose gate (Codespell and Vale increment).
