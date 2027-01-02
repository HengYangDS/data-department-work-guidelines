## Why

A second read-only review of the two Changes that fixed the pending guideline faults found
eleven faults the edits introduced or left. Three are important: the charter no longer has a
`must` sentence that requires revising a conclusion when new evidence overturns it; the data
page defines availability time in the first table differently from its own definition later on
the page; and two Changes since `v11.6.0` lack Changelog entries while an 11.4.0 entry still
cites a renamed heading's old anchor. Eight smaller faults are wording and line-width issues.

## What Changes

- [the charter](../../../../docs/governance/charter.md) restores the rule to revise a
  conclusion when new evidence overturns it, and wraps one over-width line.
- [the data page](../../../../docs/governance/data.md) aligns its availability gloss with the
  definition on the same page and restores the next action for each historical-validity
  finding.
- [the communication page](../../../../docs/governance/communicate.md) restores the answer-first
  sentence, gives "the answer" its noun, repairs the risk-preference comparison, and wraps one
  over-width line.
- [the decision page](../../../../docs/governance/decide.md) drops two repeated words and one
  name clash with the charter.
- [the delivery page](../../../../docs/governance/deliver.md) removes the repeated word from its
  chain sentence.
- [the Changelog](../../../../CHANGELOG.md) records the two Changes since `v11.6.0` and updates
  the renamed meeting heading's anchor.
- No specification, check or contributor command changes.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. The edits are wording changes, so `.openspec.yaml` sets `skip_specs: true`.

## Work duties

None.

## Impact

- `docs/governance/{charter,data,communicate,decide,deliver}.md` and `CHANGELOG.md`.
