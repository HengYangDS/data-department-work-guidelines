## Context

See the proposal for the defect. Two candidates exist for the correction and they are different
kinds of record: the Changelog entry, which a reader consults to learn what the repository does, and
the archived Change's `proposal.md`, which records what was delivered to the Forges this afternoon.

## Goals / Non-Goals

**Goals:**

- The entry's two figures become ones a reader can check: a bounded time and the release's age.

**Non-Goals:**

- Not rewriting the archive: its 14:39 falls inside the bound this Change states, so the two agree
  without touching it.
- Not changing what the CI installs or how the move was made.

## Decisions

1. **Correct the Changelog only.** The archive is the delivered artifact; editing it would make the
   record say something it never said, which is the opposite of what this Change is for.
2. **State a bound, not a time.** The message arrived between the reads of 14:38:19 and 14:42:31, and
   no clock read fell on the message itself, so a bound is the strongest true statement.
3. **Give the age at the decision.** The release stamp is `2026-12-07T11:23:31Z`; at the read of
   14:42 it was 19 hours 19 minutes old, so the entry says "about 19 hours" and a reader can judge
   the exception without recomputing it.
4. **No new Changelog entry for this Change.** Step 5 of "Make a change" asks the change to be
   recorded under `Unreleased`; this Change's whole content is that record, corrected in place, and a
   second entry about the first would state the same fact twice.

## Risks / Trade-offs

- **A reader compares the entry's bound with the archived proposal's 14:39** → it falls inside the
  bound, so they read as one statement at two precisions.
- **"About 19 hours" is approximate** → the word "about" carries it, and the release stamp is in the
  proposal for anyone who wants the exact figure.

## Migration Plan

Prose only. Rollback: revert the sentence.
