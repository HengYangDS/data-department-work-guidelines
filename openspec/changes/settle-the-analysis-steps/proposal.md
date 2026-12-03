# Proposal

## Why

After `settle-restatements-as-decided` landed on 2026-12-03, a review of its decision list found two
sentences in Use the Smallest Sufficient Model of analysis and decisions that the approved list
left wrong. Step 2 kept "You should separate observation from explanation", a weaker copy, on the
same page, of the must that now opens Keep Six Meanings Distinct: an observation is a fact, and an
explanation a hypothesis or an inference. Step 3 lost "You should offer falsifiable hypotheses"
whole, and with it the act of offering hypotheses; the Hypothesis row asks only what to state with a
hypothesis once made. The department head was asked the same day, with both options and their
effects, and chose to remove the first sentence and to restore the act without "falsifiable". Every
line number is at `d156e8ab`.

## What Changes

- **Analysis and decisions:** step 2 drops "You should separate observation from explanation"
  (line 98), and step 3 opens with "You should offer hypotheses" (line 99).
- **Changelog:** the `Unreleased` entry of `settle-restatements-as-decided` no longer lists
  offering hypotheses as looser, and lists separating observation from explanation among the edits
  that change no duty.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. `openspec/specs` was searched for "observation", "hypothesis",
"hypotheses" and "explanation": "observation" matches the requirement "Evidence-bounded use claim"
(`guidance-discovery`), which concerns observations of a guideline's use, and a scenario in
`publication`; neither concerns analysis steps. No requirement is contradicted or narrowed.

## Duties

- **Stricter, against `d156e8ab`:** step 3 again says you should offer hypotheses, as before
  `settle-restatements-as-decided`; whether each can be refuted stays with the Hypothesis row
  (should).
- **No change:** separating observation from explanation stays bound by the must to keep the six
  meanings distinct (line 59), so dropping the should in step 2 loses nothing.
- No duty that either step held at 10.3.0, which they kept until `settle-restatements-as-decided`,
  is weaker now: what they no longer state is held by the must at line 59 and by the Fact and
  Hypothesis rows (lines 64 and 65).

## Impact

- `docs/decide.md`, `CHANGELOG.md`.
- Version: the next release is major because of `state-each-tier-plainly`, so this Change does not
  set the increment.
