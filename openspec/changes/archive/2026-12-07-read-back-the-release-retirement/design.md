## Context

`CONTRIBUTING.md`'s "Publish a release" step 5 observes the peer's refs, Release and source jobs at
the tag, then says "retire only the landed Work Lane and temporary refs through ETHOS". The
observation happens before the retirement and covers none of its effect. The survey of 2026-12-07,
kept at `build/evidence/procedures-audit/2026-12-07-contributing.md`, judged every other step read
by a gate or by an explicit read-back, and this one by neither.

The section that does it right is "Retire superseded downloads", which ends "re-read the inventory
and retained digests, confirm the retired resources are gone". The release step should end the same
way: the retirement's end state is the peer's branch and tag list.

## Goals / Non-Goals

**Goals:**

- The release procedure ends with a state a maintainer reads from the peer, not with an act.
- One sentence, in the step that already owns the retirement; the gate list is untouched.

**Non-Goals:**

- Not changing what is retired or when; that rule is unchanged.
- Not adding a gate: a branch list is read, not proved, and the peer already answers
  `git ls-remote`.

## Decisions

1. **The read-back names both lists.** A release leaves a tag as well as branches, so
   `--heads` alone would miss half the state.
2. **The confirmation's content is stated, not its command form.** "Only the accepted and release
   branches and the edition's tags" is what is true; the peer's own listing is how it is read.
3. **No spec delta.** The publication and verification specs promise what is published, not how a
   maintainer confirms the cleanup; `.openspec.yaml` sets `skip_specs` and the Changelog says so.

## Risks / Trade-offs

- **The step grows by one clause.** Against it, an unread retirement is what left three refs open
  for two days in a different step; the same shape is worth one clause here.
- **The next release is far off** (after the rewrite, earliest 2027-01-02), so the clause is not
  exercised soon. It is written now because the survey that found it is today's.

## Migration Plan

Land the clause on `dev`. No state to back-fill: no release has run since the steps were written,
and the temporary refs of the last one were retired by hand.
