# Design

## Context

See `proposal.md` (Why). The question put to the department
head on 2026-12-03 gave two options: option 1 removes the step 2 sentence and restores "You should
offer hypotheses" in step 3; option 2 keeps both steps as they landed. He chose option 1.

## Goals / Non-Goals

**Goals:** step 2 no longer restates, with a weaker force, the must at line 59 that keeps the six
meanings distinct; step 3 asks again that hypotheses be offered.

**Non-Goals:**

- Step 2's label, "Bind the observations", stays, although it now fits its one sentence, on
  unknowns, only loosely: the decision covered only the two sentences, so renaming the label is a
  separate question for the department head.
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

- [Step 2's label speaks of observations while its sentence is about unknowns] → Renaming it was
  outside the decision; it goes to the department head as a separate question, and this Change
  leaves the label as it is.
