## Context

The proposal carries the reason and the release facts. Two constraints shape the edit: this morning's
Change (`bump-the-ci-supply`, landed as `3b578cdc`) already moved the same line to `2026.12.4` and
stated the cooldown there, so this Change supersedes a sentence that is two hours old; and
`mise run check` refuses projection drift, so the workflow's line must come from `ethos lane project`
rather than from an edit.

## Goals / Non-Goals

**Goals:**

- The hosted CI installs 2026.12.5, with the workflow line generated from the declaration.

**Non-Goals:**

- Not changing the cooldown rule or how it is enforced: it is the owner's instruction, not a
  repository check, and this Change records one exception to it instead of weakening it.
- Not moving the `jdx/mise-action` pin, whose source is installed ETHOS's CI model.

## Decisions

1. **Take 2026.12.5 now, at the owner's word, and say so in the Changelog.** The alternative — waiting
   until 19:23 — contradicts his instruction; the alternative of moving quietly would leave a reader
   with a Changelog that looks inconsistent with the rule stated this morning.
2. **Correct this morning's Changelog sentence in place rather than adding a second one that argues
   with it.** The page is the record of what the repository does; leaving "12.5 becomes eligible at
   2026-12-08T11:23Z" beside a new entry that installs it at 14:40 asks the reader to reconcile two
   statements. The new entry names the exception once.
3. **No check for the cooldown.** Adding one would turn a deliberate exception into a refusal, and a
   repository check that restates an owner instruction duplicates the rule's owner.

## Risks / Trade-offs

- **A release younger than 24 hours may carry a defect the cooldown exists to filter** → its named
  change is one warning, no breaking change, and no `#USAGE` line exists here to trigger it; if CI
  fails, reverting the one line and regenerating is bounded.
- **Two Changelog sentences about the same release** → decision 2 leaves one.

## Migration Plan

Land on `dev` and publish; the next CI run uses 2026.12.5. Rollback: set `mise_version` back to
`2026.12.4` and regenerate.
