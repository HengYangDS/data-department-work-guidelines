# Design

## Context

See `proposal.md` (Why). The proposal rule in `openspec/config.yaml` (lines 23 to 25 at `239b07ac`)
asks each proposal to name each work duty of members and Agents that the change adds, alters or
removes, with its owning topic section and what happens to it. It says what to name, not how to
judge the effect. `openspec instructions proposal` shows the rule to the proposal's author as a
constraint.

## Goals / Non-Goals

**Goals:** a proposal's account of each duty change is judged against everything that governs that
duty, so that what it calls stricter, looser or unchanged holds when a reviewer reads the replaced
text and the other rules.

**Non-Goals:**

- No new check or gate. ETHOS owns the shared checks, and a sentence cannot be tested mechanically
  without a list of rules per act, which the repository does not keep.
- The design and tasks rules are not changed: the proposal is where a duty change is named.
- No guideline page changes; the rule binds the maintainer writing a proposal.

## Decisions

### Decision 1: One added sentence in the existing proposal rule

The sentence follows the rule's first sentence and comes before "The topic is the duty's only
statement (DR-0007)", so that the rule reads: name the duty; judge it against what it replaces and
every rule on the same act; name other rules completely or as examples; the topic is the only
statement. The alternative, a separate bullet, would split one duty of the author across two items
that must be read together.

### Decision 2: Its wording

The sentence reads "Judge each against the text it replaces and every rule on the same act, and name
other rules either completely or as examples." "The text it replaces" is the source sentence as it
stands before the Change. "Every rule on the same act" covers the charter and every topic, since a
duty change on one page can be stricter or looser only against all the rules that bind the same act.
"Completely or as examples" lets a proposal cite a few rules without implying it read them all; a
list that reads as complete and is not was the failure in `weigh-the-unknowns`.

### Decision 3: No reason in the rule

The rule is shown verbatim to every proposal's author, so it states only the act. Its cause is in
the B4b session's closing retrospective and in this Change's proposal.

## Risks / Trade-offs

- [The sentence asks more work of every proposal that changes a duty] → It asks only what reviews
  already asked after the fact; doing it before review saves the rounds it cost on 2026-12-03.
- [Whether the rule prevents the class is unmeasured] → Only the next Changes that alter a duty can
  show it; the next daily retrospectives read their reviews for the same finding.
- [Whether `openspec instructions proposal` shows the new sentence is unproved until the edit] → Task
  2.2 reads the instruction after the edit.
