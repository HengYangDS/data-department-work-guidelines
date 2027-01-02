# Design

## Context

See [proposal.md](proposal.md). The head said 「修掉待修清单里仍在的项」 on 2027-01-02. The list at
`build/evidence/pending-guideline-faults.md` was recorded 2026-12-19 at `2151d992` and was never
re-verified against the text since the topic pages were rewritten. Each entry was checked
against `dev` `2fff6c34`: some no longer match the text (already fixed by later Changes) and the
rest are fixed here with the smallest edit that removes the fault.

## Goals / Non-Goals

**Goals:**

- Every still-standing fault that can be fixed by a local wording or structure edit is fixed in
  its owning page, with the meaning kept.

**Non-Goals:**

- Reworking a whole section (the two framing checklists in `decide.md`, the owner
  classifications in `data.md`, the "X, not Y" habit as a class).
- Renaming the recruitment-model function names (O2) without the head's model text.
- Adding or changing a requirement or a check.

## Decisions

### 1. Check before fixing, fix at the owning page

Each item was re-read in the current page before an edit. Items whose text is gone (the
"Meanings" heading, `canonical_for`, "without exhausting them", "first two", "hard boundary") stay
closed. A rule said twice is left in the page that owns it (the revision rule stays in
`charter.md`, the two reader tests become one).

### 2. Smallest edit, meaning kept

Word changes stay inside the sentence that carried the fault; the rule text keeps its modal verb
and scope. Where a heading changes (`communicate.md` Meetings), the task-map link moves with it.

## Risks / Trade-offs

- A wording edit could shift an anchor or a cross-link → the task map and any anchor reference
  are updated in the same edit and the check runs on the head.
- A "fault" judgment is the reviewer's, not a test → the recheck table in the evidence records
  what was changed and what was left, for the head to review.
