## MODIFIED Requirements

### Requirement: Published history changes only by a recorded exception

Both Forges SHALL carry the same signed commit graph, merges included, and
protect the accepted and release branches, with required source checks and
trusted signatures, and the release tags against force pushes and deletion.
Published commits, signed tags, original release notes and historical
acceptance evidence SHALL NOT be rewritten, recreated or deleted, except in the
one rewrite DR-0006 records, as its `updated_by` chain of decision records
allows, which SHALL change only what they allow.

#### Scenario: A governed integration reaches both peers

- **WHEN** an exact signed integration contains a merge commit and passes the
  declared proof and source checks
- **THEN** both peers accept the same commit graph without squashing, rewriting
  accepted history, or bypassing the required checks
- **AND THEN** publication is verified through each exact ref and actual source
  jobs.

#### Scenario: A change goes beyond the recorded exception

- **WHEN** a new commit would differ from its original in a way the decision
  records that set the rewrite's exception do not allow
- **THEN** the result is outside the exception and is not published.

#### Scenario: Another rewrite is proposed

- **WHEN** a later change would rewrite, recreate or delete a commit published
  on the accepted or release branch, a signed tag, original release notes or
  historical acceptance evidence
- **THEN** this exception does not cover it
- **AND THEN** it proceeds only after a new decision record and Change amend
  this requirement.
