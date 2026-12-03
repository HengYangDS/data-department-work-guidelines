# Proposal

## Why

Two Changes landed on 2026-12-03 misjudged what they did to duties, and each misjudgment was found
only by review. In `settle-restatements-as-decided`, effects listed when its options were chosen
were found during implementation to be overstated or not named, for Before Acting's record, an
Agent's output and an Agent's stop at delegation
(`openspec/changes/archive/2026-12-03-settle-restatements-as-decided/design.md`, lines 10 to 14).
In `weigh-the-unknowns`, the Duties section's claim that no duty changes was shown by its review to
need judgment against the charter's rule-reading text (commit `d83ed458`), and its list of the other
rules on unknowns was shown by its re-check to read as complete when it was not (commit `116bad50`).
In both, an effect was judged against the first text read, not against the text before the Change
and every other rule on the same act.

The proposal rule in `openspec/config.yaml` asks each proposal to name the duties it changes; it
does not say what to judge their change against. `openspec instructions proposal` shows that rule to
every proposal's author. The department head decided on 2026-12-03 that the rule should say it.

## What Changes

- **OpenSpec configuration:** the proposal rule that asks each proposal to name the work duties of
  members and Agents that its Change adds, alters or removes (`openspec/config.yaml` lines 23 to 25
  at `239b07ac`) gains one sentence: judge what happens to each against the text before the Change
  and every other rule on the same act in the charter and the topics; name all of those rules, or
  mark those named as examples.
- **Changelog:** the `Unreleased` entry that records the proposal rule says what it now asks.
- No guideline page, specification, Skill file or decision record changes.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. `openspec/specs` was searched for "duty", "duties", "proposal",
"restate", "example" and "complete". The only requirement on how a Change names a work duty of
members and Agents is the scenario "A Change alters a duty" of "Unique normative owner"
(`guidance-discovery`): the proposal names the duty and what happens to it. The new sentence says
what that naming is judged against and neither contradicts nor narrows the scenario. The scenario
"A maintenance duty is proposed as repository code" (`verification`) concerns a maintenance duty
that a check would own, not a work duty, and is not touched.

## Duties

None. The rule binds the maintainer writing a Change's proposal, not members or Agents doing Data
Department work; no topic section changes.

## Impact

- `openspec/config.yaml`, `CHANGELOG.md`.
- Every later proposal's author sees the longer rule through `openspec instructions proposal`.
- Version: the release that carries `state-each-tier-plainly` takes a major increment
  (`openspec/changes/archive/2026-12-02-state-each-tier-plainly/proposal.md`, Impact), and no
  release carries it yet (no tag contains its archive commit `566bc7d5`), so this Change does not
  set the increment.
