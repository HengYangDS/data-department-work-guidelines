# Proposal

## Why

On 2026-12-03 the B4b session's changes misjudged duty changes three times, each caught only by a later
review: its approved decision list overstated two effects (R2 and U1) and missed a loosening (O6), and
the Duties section of `weigh-the-unknowns` reached review first checked against one sentence and then
against a list that read as complete and missed three rules. Its closing retrospective
(`build/evidence/retrospectives/2026-12-03.md`, rows 1, 2 and 6 and "Recurring causes") traces these,
and the same day's earlier rows, to one cause: a claim's scope or effect is taken from the first source
read, not derived again from every source that governs it. Memory notes did not stop the class. The
rule in `openspec/config.yaml` that asks each proposal to name the duties it changes is shown to every
proposal's author by `openspec instructions proposal`, so the correction belongs there. The department
head gave this Change to this session on 2026-12-03 at 18:20.

## What Changes

- **OpenSpec configuration:** the proposal rule that asks each proposal to name the work duties of
  members and Agents that it adds, alters or removes (`openspec/config.yaml` lines 23 to 25 at
  `239b07ac`) gains one sentence: judge each such change against the text it replaces and every rule
  on the same act, and name other rules either completely or as examples.
- **Changelog:** one `Changed` entry under `Unreleased`.
- No guideline page, specification, Skill file or decision record changes.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. `openspec/specs` was searched for "duty", "duties", "proposal", "restate",
"example" and "complete". The only requirement on a proposal's duties is the scenario "A Change alters
a duty" of "Unique normative owner" (`guidance-discovery`): the proposal names the duty and what
happens to it. The new sentence asks how that naming is judged and neither contradicts nor narrows the
scenario.

## Duties

None. The rule binds maintainers writing a Change's proposal, not members or Agents doing Data
Department work; no topic section changes.

## Impact

- `openspec/config.yaml`, `CHANGELOG.md`.
- Every later proposal's author sees the longer rule through `openspec instructions proposal`.
- Version: the next release is major because of `state-each-tier-plainly`, so this Change does not set
  the increment.
