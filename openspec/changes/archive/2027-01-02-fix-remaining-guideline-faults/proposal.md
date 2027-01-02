## Why

The recheck of the pending list fixed the local faults that were clearly actionable in Change
`fix-pending-guideline-faults`. Five items recorded there as left are still local wording edits:
a completion condition outside the list in `deliver.md`, a table row restated as prose in
`communicate.md`, the unclear "neither label" in `human-agent.md`, the unattached "The same
care" in the README, and the Agent sentence inside the retirement paragraph in `data.md`.

## What Changes

- [the delivery page](../../../../docs/governance/deliver.md) puts the L1, L2 and repeated-work
  condition into the completion list.
- [the communication page](../../../../docs/governance/communicate.md) moves the escalation detail
  into its table row and drops the restated sentence.
- [the human-agent page](../../../../docs/governance/human-agent.md) names the two labels.
- [the README](../../../../README.md) states the standard for expression in full.
- [the data page](../../../../docs/governance/data.md) removes the Agent sentence from the
  retirement paragraph.
- No specification, check or contributor command changes.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. The edits are wording changes, so `.openspec.yaml` sets `skip_specs: true`.

## Work duties

None.

## Impact

- `docs/governance/{deliver,communicate,human-agent,data}.md` and `README.md`.
