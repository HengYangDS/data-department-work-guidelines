## Why

The owner approved the recommendations of 2027-01-02 for the last three pending-list
items (`build/evidence/pending-guideline-faults-remaining-brief.md`):

- F45: the illustrative escalation in `communicate.md` does not follow the four-part
  order its section states.
- F49: `human-agent.md` states two duties four or five times each: the member retains
  responsibility, and the member checks Agent output before submitting.
- F30: `data.md` names owners in two classifications: the responsibilities table
  (domain, production, platform, governance, delivery) and a second set (business and
  data-model owners, development owner, technical owner, product owner, engineering
  owners, professional owners).

## What Changes

- `docs/governance/communicate.md`: the illustrative escalation is rewritten so its
  paragraphs follow Risk, Impact, Containment and Decision in order, keeping its facts.
- `docs/governance/human-agent.md`: each of the two duties is stated once, at its owning
  place; the role-table cell and the closing sentence keep only what they add.
- `docs/governance/data.md`: the case and later sections use the five responsibility
  names (domain owner, production owner, platform owner, governance owner, delivery
  owner); function names from the nine-function table stay where they name a function.
- `CHANGELOG.md` records the edits under `Unreleased`.

No specification or check changes.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. The edits are wording fixes, so `.openspec.yaml` sets `skip_specs: true`.

## Impact

`docs/governance/communicate.md`, `docs/governance/human-agent.md`,
`docs/governance/data.md`, `CHANGELOG.md`.
