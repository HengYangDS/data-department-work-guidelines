## Why

A read-only fourth review of `e9a18340..24576f7a` (the terminology unification) found three
sentences whose meaning slipped during the edit:

- `charter.md` says clarifying the order of a project "does not grant the authority to waive
  an obligation; you must establish the authority to act". Before the edit the second clause
  required the authority to waive the obligation itself.
- `README.md` now says the guidelines keep apart the six meanings "and say who answers for
  each". The six-meanings table names a source or owner for Fact, Decision and Action, but
  none for Hypothesis, Inference or Judgment.
- `human-agent.md` says an Agent "must check the before acting preconditions", a noun stack
  that does not read cleanly and names a list the linked section no longer calls
  preconditions.

## What Changes

- `docs/governance/charter.md` requires the authority to waive an obligation itself.
- `README.md` says who answers for a fact, a decision, and an action.
- `docs/governance/human-agent.md` checks the conditions in [before acting](../../../../docs/governance/deliver.md#before-acting).
- `CHANGELOG.md` records the fixes under `Unreleased`.

No specification or check changes.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. The edits are wording fixes, so `.openspec.yaml` sets `skip_specs: true`.

## Impact

`docs/governance/charter.md`, `docs/governance/human-agent.md`, `README.md`, `CHANGELOG.md`.
