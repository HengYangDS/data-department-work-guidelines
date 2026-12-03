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
and 87). Read as naming acts, "Weigh the unknowns" names none beyond the should at line 97. Read the
same way, "Bind the observations" named what step 2 asked in `v10.3.0` besides the unknowns:
attaching source and time to important facts, and separating observation from explanation. Line 59
and the Fact row at line 64 now hold both, as the archived proposal of
`settle-restatements-as-decided` (line 38) and the archived design of `settle-the-analysis-steps`
(Decision 1) record. The Change edits no other line of `docs/`, so every other rule on unknowns
keeps its text and force. Among them: on this page, the must to answer which unknowns matter (lines
27 and 33) and the should to explain which judgment information could change (lines 43 and 44); the
must to explain how missingness, delay, conflict and anomalies affect the conclusion (`docs/data.md`
lines 64 and 65); the should to present unknowns (`docs/communicate.md` line 146) and the should to
say which unknowns matter (lines 201 and 210); members' disclosure of unknowns (`docs/evolve.md`
lines 193 to 195); and an Agent's must to build the smallest sufficient model (`docs/human-agent.md`
lines 117 and 118), which links the section's anchor, not the label.

## Impact

- `docs/decide.md`, `CHANGELOG.md`.
- Version: the release that carries `state-each-tier-plainly` takes a major increment
  (`openspec/changes/archive/2026-12-02-state-each-tier-plainly/proposal.md`, Impact), and no
  release carries it yet (no tag contains its archive commit `566bc7d5`), so this Change does not
  set the increment.
