# Design

## Context

See `proposal.md` (Why). Every line number here is at `d156e8ab`. The question put to the department
head on 2026-12-03 gave two options: option 1 removes the step 2 sentence and restores "You should
offer hypotheses" in step 3; option 2 keeps both steps as they landed. He chose option 1.

## Goals / Non-Goals

**Goals:** step 2 no longer restates, with a weaker force, the six meanings' must; step 3 asks again
that hypotheses be offered.

**Non-Goals:**

- Step 2's label, "Bind the observations", stays: the decision covered only the two sentences, and
  the step still ties what is known and unknown to the decision.
- "Falsifiable" is not restored: the Hypothesis row asks, for every hypothesis, what observation
  could refute it.
- No new Changelog entry: the `Unreleased` entry of `settle-restatements-as-decided` is updated, so
  that the section states the change from 10.3.0 as it now stands.

## Decisions

### Decision 1: Step 2 keeps only the unknowns

Step 2 reads "You should state how each unknown affects the decision." Separating observation from
explanation is distinguishing a fact from a hypothesis or an inference, which the sentence before
the table makes a must for every member and Agent.

### Decision 2: Step 3 opens by offering hypotheses

Step 3 reads "You should offer hypotheses. You should check counterexamples, …". The act comes
first because the step tests what it offers; the duty stays should, as it was.

## Risks / Trade-offs

- [Step 2 now has one sentence under a label about observations] → The label names tying the
  observations to the decision, which stating how each unknown affects it still does; changing it
  was outside the decision.
