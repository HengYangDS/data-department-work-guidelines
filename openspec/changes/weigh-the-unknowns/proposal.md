# Proposal

## Why

Since `settle-the-analysis-steps`, step 2 of Use the Smallest Sufficient Model in analysis and
decisions holds one sentence, "You should state how each unknown affects the decision", under the
label "Bind the observations". The label speaks of observations and the sentence of unknowns. The
review of that Change raised it, and renaming the label was outside its decision. On 2026-12-03 the
department head was asked whether to rename it "Weigh the unknowns" and chose to. Every line number
is at `14ef80fb`.

## What Changes

- **Analysis and decisions:** step 2's label reads "Weigh the unknowns" (line 97).
- **Changelog:** one `Changed` entry under `Unreleased`.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. The repository was searched for "Bind the observations" and "Weigh the
unknowns" in `docs/`, `README.md`, `AGENTS.md`, `CONTRIBUTING.md`, `.agents/`, `openspec/specs/`
and `CHANGELOG.md`; the only match is the label itself. No requirement is affected.

## Duties

None change. A step's label names the step; the sentence under it holds the duty, and it is
unchanged.

## Impact

- `docs/decide.md`, `CHANGELOG.md`.
- Version: the next release is major because of `state-each-tier-plainly`, so this Change does not
  set the increment.
