# Proposal

## Why

The task map (`docs/README.md` at `bdd6bc99`) is the fixed set of reader questions that ETHOS
request 8 asks a repository to supply: each entry pairs a work question with the section that
answers it, and the `markdown-links` gate checks every anchor on every edition. A reader who had not
seen the work walked all twelve entries once on 2026-12-02
(`build/evidence/b4d/walk-bdd6bc99.md`). Every anchor resolves and none leads to a wrong section,
but four entries promise more than their section says (establishing authority, framing a decision,
assessing a period or a promotion, improving a practice), and the map has no route for what a grade
expects, promotion, hiring, a decision document, a meeting, review before sending, or stop and
handoff, though each has its own section.

## What Changes

- The four entries say only what their section holds; the rest of what they promised is reached by
  a sub-entry that links its own section.
- Assessing a period and deciding a promotion become separate entries, and new entries reach what a
  grade expects and hiring.
- Sub-entries reach a decision document, a meeting and review before sending (under preparing an
  update) and stop and handoff (under delegating to an Agent).
- The Changelog records the change.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. The guidance-discovery requirement that a work question reaches the
section that owns its action already covers the change; no requirement changes.

## Duties

- **Altered:** none; the task map states no rule.

## Impact

- `docs/README.md`, `CHANGELOG.md`.
- Where ETHOS's reader runner (request 8) would join: it replays the task map's entries; nothing is
  built for it here.
