## MODIFIED Requirements

### Requirement: Published history changes only by the recorded decision

Both Forges SHALL carry the same signed commit graph, merges included, and SHALL
protect the accepted and release branches, with required source checks and
trusted signatures, and the release tags against force pushes and deletion.
Published commits on those branches, signed tags, original release notes and
historical acceptance evidence SHALL NOT be rewritten, recreated or deleted,
except in the one rewrite DR-0006, DR-0010 and DR-0012 record, which SHALL
change only what its scenarios allow.

#### Scenario: A governed integration reaches both peers

- **WHEN** an exact signed integration contains a merge commit and passes the
  declared proof and source checks
- **THEN** both peers accept the same commit graph without squashing, rewriting
  accepted history, or bypassing the required checks
- **AND THEN** publication is verified through each exact ref and actual source
  jobs.

#### Scenario: The decided rewrite reaches a peer

- **WHEN** the rewrite is published to GitLab or GitHub
- **THEN** each new commit has its original's author, committer and dates, the
  counterparts of its original's parents, and its original's tree except where a
  replacement this requirement allows changes a blob
- **AND THEN** its message is its original's without the line "Generated with
  Claude Code", without any co-author line that names an agent and without the
  blank line above either, with each declared private peer identity replaced by
  its keyed marker and each quoted original id replaced by its counterpart's id
- **AND THEN** each new commit and each recreated tag verifies with a trusted
  signature, and each recreated tag names the counterpart of its original's
  commit and keeps its name and message
- **AND THEN** that peer's accepted and release branches name the counterparts
  of their former heads and pass their declared source jobs
- **AND THEN** the peer, having lifted protection only while the rewrite ran,
  again protects those branches and the release tags, with force pushes and
  deletions prohibited, as re-read from the peer
- **AND THEN** each Release of a recreated tag carries its original notes
- **AND THEN** every full-id pin of a replaced commit that the operator's search
  before the batch finds, including those in `ddwg-film` and
  `ddwg-essentials-film`, points to the counterpart in the same batch.

#### Scenario: A declared private peer identity is replaced

- **WHEN** the rewrite rebuilds a blob or a message that holds a private peer
  identity its record declares
- **THEN** each occurrence is replaced by the keyed marker of the declared entry
  it matches, which derives from the recorded key and names no host, port or path
- **AND THEN** a marker the original already carries stays as it is when it
  equals the marker of a declared entry, because it names that same identity
- **AND THEN** the rebuilt blob or message holds no other occurrence of the
  declared identity.

#### Scenario: A quoted original id is mapped

- **WHEN** the rewrite rebuilds a blob or a message that quotes a hex token of
  seven to forty hex digits that prefixes one original commit or tag it replaces
- **THEN** the rebuilt text names that original's counterpart id
- **AND THEN** the rebuilt history quotes no replaced commit or tag by its
  original id.

#### Scenario: A recreated tag is qualified

- **WHEN** a recreated tag is published
- **THEN** it is qualified by its commit being the counterpart of the commit its
  original named, whose tree keeps every entry and holds a different blob only
  where a replacement this requirement allows changes it, instead of new source
  jobs at that commit
- **AND THEN** the source jobs that the tag push starts, which run the CI
  definition in that tag's commit, are recorded in the Change that follows the
  rewrite but not required.

#### Scenario: A replaced commit is cited

- **WHEN** the rewrite has been published
- **THEN** before the next edition is released, the accepted branch tracks a map
  from each replaced commit to its counterpart
- **AND THEN** a citation of a replaced commit resolves through that map.

#### Scenario: The rewrite would change more than the line

- **WHEN** a new commit would differ from its original in anything but the line
  "Generated with Claude Code", a co-author line that names an agent, the blank
  line above either, its parents' ids, its signature, the replacement of a
  declared private peer identity by its keyed marker, the mapping of a quoted
  original id, or a recreated tag in its name or message
- **THEN** the result is outside the exception and is not published.

#### Scenario: Another rewrite is proposed

- **WHEN** a later change would rewrite, recreate or delete a commit published
  on the accepted or release branch, a signed tag, original release notes or
  historical acceptance evidence
- **THEN** this exception does not cover it
- **AND THEN** it proceeds only after a new decision record and Change amend
  this requirement.
