# publication Specification

## Purpose

State what the repository promises the projects that cite it: how versions
change, that published history stays fixed, when an edition counts as released
on a Forge, and how to cite an exact edition.

## Requirements

### Requirement: Versions follow the compatibility of the public surface

The public surface is normative duties, stable member and Agent routes, and
contributor commands. Incompatible changes to it SHALL increment major,
compatible additions or deprecations minor, and compatible fixes patch. The
official Change SHALL review compatibility rather than infer it from formatting.

#### Scenario: A documented contributor command is retired

- **WHEN** a Change retires a documented contributor command
- **THEN** the official Change identifies the compatibility break and the next
  release takes a major increment
- **AND THEN** the migration guidance names the replacing command.

#### Scenario: A section moves

- **WHEN** a Change moves a section that a stable route reaches
- **THEN** the old heading stays with one line that points to the new place
- **AND** the Changelog lists the moved anchor
- **AND THEN** the move alone does not take a major increment.

### Requirement: Published history changes only by the recorded decision

Both Forges SHALL carry the same signed commit graph, merges included, and SHALL
protect the accepted and release branches, with required source checks and
trusted signatures, and the release tags against force pushes and deletion.
Published commits on those branches, signed tags, original release notes and
historical acceptance evidence SHALL NOT be rewritten, recreated or deleted,
except in the one rewrite DR-0006 and DR-0013 record, which SHALL change only
what its scenarios allow.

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
- **AND THEN** the peer protects those branches and the release tags, with force
  pushes and deletions prohibited, as re-read from the peer
- **AND THEN** each Release of a recreated tag carries its original notes
- **AND THEN** every full-id pin of a replaced commit that the operator's search
  before the batch finds, including those in `ddwg-film` and
  `ddwg-essentials-film`, points to the counterpart in the same batch.

#### Scenario: The rewrite goes into a new project

- **WHEN** the rewrite is published to a peer
- **THEN** it goes into a new project under the old project's name
- **AND THEN** the old project may be deleted, with its runs or pipelines and
  its pull or merge requests, only after all of the following: a copy outside
  both Forges holds its branches and tags and every commit that they, its
  requests and its runs or pipelines name or reach, and has been restored as a
  test since it last changed; both new projects have been read back as "The
  decided rewrite reaches a peer" asks; the list below is complete in that copy;
  and the repository owner has then approved the deletion of that project
- **AND THEN** that copy stays until a later decision ends it
- **AND THEN** before the next edition is released, the accepted branch tracks,
  beside the commit map, a list of the old project's runs or pipelines and its
  pull or merge requests, each with its number, its commit, its date and the
  result of every attempt, and with no private peer identity.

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

### Requirement: An edition is released on a Forge by that Forge's own evidence

An edition SHALL count as released on a Forge only when that Forge holds its
signed release tag and Release, its declared source jobs passed at the
release-cut commit before the tag was first created, and the declared live link
gate passed once its targets existed, apart from links to an unselected Forge,
whose failures stay pending and are not reported as passed. An unavailable
unselected Forge SHALL NOT block the selected one.

#### Scenario: A maintainer prepares and publishes a release

- **WHEN** an authorized maintainer starts from the accepted source
- **THEN** the signed tag, the selected Forge's Release, and its source jobs
  at the release-cut commit are observed before that peer's completion
- **AND THEN** unobserved other-peer delivery remains an open obligation.

#### Scenario: One publication or host qualification is missing

- **WHEN** a Forge Release, a declared host's source job, or the release link
  check has not been observed at the selected source
- **THEN** that peer's claim stays open while the checks that actually passed
  are reported
- **AND THEN** an earlier tag job, local source check, or peer Forge result does
  not substitute for the missing observation.

#### Scenario: A release is prepared but not yet tagged

- **WHEN** a dated Changelog section for the current version is committed
  without its tag
- **THEN** source verification may pass for preparation
- **AND THEN** no Forge Release or signed tag is claimed from that heading, a
  branch, or a CI result.

#### Scenario: A second Forge receives an already published edition

- **WHEN** the same edition is later published to another Forge
- **THEN** that Forge's own source jobs pass at the same release-cut commit
- **AND THEN** the existing signed tag object and unchanged notes are published
  without recreating the edition.

#### Scenario: A tag is recreated in the decided rewrite

- **WHEN** a tag recreated in the rewrite that "Published history changes only by
  the recorded decision" allows is published
- **THEN** it is qualified as that requirement says, not by source jobs before its
  creation.

### Requirement: Citations name a signed release tag

The repository's public entry SHALL tell readers and projects that use or cite an
exact edition to name its signed release tag, not a commit or a branch.

#### Scenario: A project cites the guidelines

- **WHEN** a project records which edition of the guidelines it follows
- **THEN** the repository's public entry tells it to name the edition's signed
  release tag.
