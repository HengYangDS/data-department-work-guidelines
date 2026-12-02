# Proposal

## Why

The charter's Roles and Records defines the work record, "the record the team already keeps for the
work, such as its ticket, review, project document, or product record". Four topics name their own
places for a record instead (the B4b map, `build/evidence/b4b-links/map.md`, section 2.3, taken at
`7a63c52c`). Three of them are replaced here: the lists of execution and delivery and of data
quality and adoption by the charter's term, and the one of analysis and decisions by the paragraph
after its questions; a reader met four lists for one record. The department head's direction for
this work, given on 2026-12-02, is to state the essence and remove restatements, without adding
fields or criteria for consistency.

## What Changes

- **Execution and delivery, Before Acting:** L1 and L2 work keeps the record that the charter's risk
  levels require in the existing work record, instead of "using the existing ticket, review, or
  project document".
- **Data quality and adoption, Ownership and Change Boundaries:** the accountable owner, decision
  mandate and acceptor of L1 and L2 work are named in the existing work record, instead of "the
  existing work or product record".
- **Analysis and decisions, Frame the Right Problem:** the framing questions open with "You must
  answer:" instead of naming a ticket, discussion or proposal; the paragraph after the questions
  already says where the answers go, one conversation for a low-risk matter and a reviewable record
  for L1 and L2 work.
- **Changelog:** one `Changed` entry.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. The requirement "A reader can tell what binds and whom"
(`openspec/specs/guidance-discovery/spec.md`) asks the charter to give the shared roles and records
a section and anchor; this Change makes the topics rely on it. No requirement is contradicted or
narrowed.

## Duties

- No duty is added, removed or altered. The charter's list is open ("such as") and includes the
  product record, so no carrier that deliver or data named is excluded; the framing questions in
  analysis and decisions keep their must, and where the answers go stays as the paragraph after the
  questions and the charter's risk levels say.

## Impact

- `docs/decide.md`, `docs/deliver.md`, `docs/data.md`, `CHANGELOG.md`.
- Version: under the publication requirement "Versions follow the compatibility of the public
  surface", a compatible fix, which on its own would be a patch. The next release is major because
  of `state-each-tier-plainly`.
