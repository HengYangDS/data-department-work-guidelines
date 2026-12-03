# Design

## Context

See `proposal.md` (Why). The proposal rule in `openspec/config.yaml` (lines 23 to 25 at `239b07ac`)
asks each proposal to name each work duty of members and Agents that its Change adds, alters or
removes, with its owning topic section and what happens to it. It says what to name, not what to
judge the change against. `openspec instructions proposal` shows the rule, and not this design, to
the proposal's author, so the sentence must be clear without the design.

## Goals / Non-Goals

**Goals:** a proposal's account of each duty change is judged against everything that governs that
duty, so that what it calls stricter, looser or unchanged holds when a reviewer reads the text
before the Change and the other rules.

**Non-Goals:**

- No new check or gate. ETHOS owns the shared checks, and a sentence cannot be tested mechanically
  without a list of rules per act, which the repository does not keep.
- The design and tasks rules are not changed: the proposal is where a duty change is named.
- No guideline page changes; the rule binds the maintainer writing a proposal.

## Decisions

### Decision 1: One added sentence in the existing proposal rule

The sentence follows the rule's first sentence and comes before "The topic is the duty's only
statement (DR-0007)", so that the rule reads: name the duty; judge what happens to it; say which
rules the judgment used; the topic is the only statement. A separate bullet would split one duty of
the author across two items that must be read together.

### Decision 2: Its wording

The sentence reads "Judge what happens to each against the text before the Change and every other
rule on the same act in the charter and the topics; name all of those rules, or mark those named as
examples."

- "What happens to each" is the rule's own term for the effect: stricter, looser, unchanged, added
  or removed.
- "The text before the Change" covers a duty that is added or removed as well as one that is
  altered: an added duty is judged against the text that held nothing, a removed one against the
  text that held it.
- "In the charter and the topics" bounds "every other rule": those are the pages that state work
  duties (DR-0007).
- "Name all of those rules, or mark those named as examples" asks the proposal to say which reading
  its list is. A list that reads as complete and is not was the failure in `weigh-the-unknowns`.

### Decision 3: No reason in the rule

The rule is shown verbatim to every proposal's author, so it states only the act. Its cause is in
this Change's proposal.

### Decision 4: The Changelog entry that already records the rule says the new part

The proposal rule entered after 10.3.0 (`ce38a777`; `git show v10.3.0:openspec/config.yaml` has no
such rule), and the `Unreleased` entry for DR-0007 already records it. That entry now says what the
rule asks, so the section states the change from 10.3.0 once.

## Risks / Trade-offs

- [The sentence asks more work of every proposal that changes a duty] → It asks before review what
  reviews asked afterwards on 2026-12-03; whether it saves review rounds is unmeasured.
- [Whether the rule prevents such misjudgments is unmeasured] → Only the next Changes that alter a
  duty can show it; their reviews are read for the same finding.
- [Whether `openspec instructions proposal` shows the new sentence is unproved until the edit] →
  Task 2.2 reads the instruction after the edit.
