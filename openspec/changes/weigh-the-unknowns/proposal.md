# Proposal

## Why

Since `settle-the-analysis-steps`, step 2 of Use the Smallest Sufficient Model in analysis and
decisions holds one sentence, "You should state how each unknown affects the decision", under the
label "Bind the observations". The label speaks of observations and the sentence of unknowns. That
Change's design records the mismatch and leaves the rename outside its decision
(`openspec/changes/archive/2026-12-03-settle-the-analysis-steps/design.md`, Risks). On 2026-12-03
the department head was asked whether to rename the label "Weigh the unknowns" and chose to. Every
line number is at `14ef80fb`.

## What Changes

- **Analysis and decisions:** step 2's label reads "Weigh the unknowns" (line 97).
- **Changelog:** one `Changed` entry under `Unreleased`.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. At `14ef80fb`, `git grep -i` for "Bind the observations" and "Weigh the
unknowns" in `docs/`, `README.md`, `AGENTS.md`, `CONTRIBUTING.md`, `.agents/`, `openspec/specs/` and
`CHANGELOG.md` matched only line 97 of `docs/decide.md`, the label itself. No requirement is
affected.

## Duties

None change. How to Read a Rule (`docs/charter.md`) gives force to must, should and may, and to a
rule stated as fact in a body section. A step's label has no rule word and states no fact, and each
label heads sentences that carry their own force, as step 1's heads a should and a must (lines 86
and 87). "Weigh the unknowns" names no act beyond the should at line 97. The other rules on unknowns
keep their text and force: the must to answer which unknowns matter (lines 27 and 33), the should to
present unknowns (`docs/communicate.md` line 146), members' disclosure of unknowns (`docs/evolve.md`
lines 193 to 195), and an Agent's must to build the smallest sufficient model (`docs/human-agent.md`
lines 117 and 118), which links the section's anchor, not the label.

## Impact

- `docs/decide.md`, `CHANGELOG.md`.
- Version: the next release is major because of `state-each-tier-plainly`, so this Change does not
  set the increment.
