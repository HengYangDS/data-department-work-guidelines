## ADDED Requirements

### Requirement: Published history changes only by the recorded decision

Commits published on `dev` and `main`, signed tags, original release notes and
historical acceptance evidence SHALL NOT be rewritten, recreated or deleted,
except in the one rewrite that DR-0006 records. It SHALL only delete the line
"Generated with Claude Code" and the blank line above it, re-parent and sign
each new commit, sign each recreated tag, keep tag names, tag messages and
release notes, lift protection only while it runs, and ship with the moved
full-id pins of replaced commits.

#### Scenario: The decided rewrite reaches a peer

- **WHEN** the rewrite is published to GitLab or GitHub
- **THEN** each new commit has its original's tree, author, committer and
  dates, its message without that line and the blank line above it, and the
  counterparts of its original's parents
- **AND THEN** each new commit and each recreated tag verifies with a trusted
  signature, and each recreated tag names the counterpart of its original's
  commit
- **AND THEN** that peer's `dev` and `main` name the counterparts of their
  former heads and pass their declared source jobs
- **AND THEN** the peer again protects `dev`, `main` and `v*` tags, with force
  pushes and deletions prohibited, as re-read from the peer
- **AND THEN** each Release of a recreated tag carries its original notes
- **AND THEN** every full-id pin of a replaced commit that the operator's search
  before the batch finds, including those in `ddwg-film` and
  `ddwg-essentials-film`, points to the counterpart in the same batch.

#### Scenario: A recreated tag is qualified

- **WHEN** a recreated tag is published
- **THEN** it is qualified by its commit having the same tree as the commit its
  original named, instead of new source jobs at that commit
- **AND THEN** the source jobs that the tag push starts, which run the CI
  definition in that tag's commit, are recorded in the Change that follows the
  rewrite but not required.

#### Scenario: A replaced commit is cited

- **WHEN** the rewrite has been published
- **THEN** before the next edition is released, `dev` tracks a map from each
  replaced commit to its counterpart
- **AND THEN** a citation of a replaced commit resolves through that map.

#### Scenario: The rewrite would change more than the line

- **WHEN** a new commit would differ from its original in anything but that
  line, the blank line above it, its parents' ids and its signature, or a
  recreated tag in its name or message
- **THEN** the result is outside the exception and is not published.

#### Scenario: Another rewrite is proposed

- **WHEN** a later change would rewrite, recreate or delete a commit published
  on `dev` or `main`, a signed tag, original release notes or historical
  acceptance evidence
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
