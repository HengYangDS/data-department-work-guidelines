## ADDED Requirements

### Requirement: Published history changes only by the recorded decision

Published commits and signed release tags SHALL NOT be rewritten, recreated or
deleted, except once: in the rewrite that the repository owner decided on
2026-12-01, which DR-0006 records. That rewrite SHALL only remove the line
`Generated with Claude Code` from commit messages and sign each replaced
commit. Each SHALL keep its tree, author, committer, dates and the counterparts
of its parents, and each tag its name and message.

#### Scenario: The decided rewrite reaches a peer

- **WHEN** the rewrite is published to GitLab or GitHub
- **THEN** each recreated tag verifies with a trusted signature, and its commit
  has the same tree as the commit that the original tag named
- **AND THEN** that peer's `dev` and `main` name the counterparts of their
  former heads, pass their declared source jobs, and are protected again with
  force pushes and deletions prohibited
- **AND THEN** each Release of a recreated tag keeps its original notes
- **AND THEN** the repository tracks a map from each replaced commit to its
  counterpart, so that a citation of a replaced commit still resolves.

#### Scenario: The rewrite would change more than the line

- **WHEN** a replaced commit's tree, author, committer, dates or message other
  than that line would differ from the original's
- **THEN** the result is outside the exception and is not published.

#### Scenario: Another rewrite is proposed

- **WHEN** a later change would rewrite, recreate or delete a published commit
  or signed release tag
- **THEN** this exception does not cover it
- **AND THEN** it proceeds only after a new decision record and Change amend
  this requirement.

## MODIFIED Requirements

### Requirement: Publication peers preserve the governed commit graph

GitLab and GitHub SHALL retain the same signed commit graph, including governed
merge commits. Fast-forward acceptance SHALL advance refs without rewriting
accepted parent provenance. Both `dev` and `main` SHALL remain protected with
required source checks and trusted signatures; force pushes and deletions SHALL
remain prohibited. Provider-specific history rules SHALL admit that graph. The
one exception is the rewrite that "Published history changes only by the
recorded decision" allows.

#### Scenario: A governed integration reaches both peers

- **WHEN** an exact signed integration contains a merge commit and passes the
  declared proof and source checks
- **THEN** both peers accept the same commit graph without squashing, rewriting
  accepted history, or bypassing the required checks
- **AND** publication is verified through each exact ref and actual source jobs.
