## ADDED Requirements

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

### Requirement: Published history changes only by the recorded decision

Both Forges SHALL carry the same signed commit graph, merges included, and SHALL
protect the accepted and release branches, with required source checks and
trusted signatures, and the release tags against force pushes and deletion.
Published commits on those branches, signed tags, original release notes and
historical acceptance evidence SHALL NOT be rewritten, recreated or deleted,
except in the one rewrite DR-0006 records, which SHALL change only what its
scenarios allow.

#### Scenario: A governed integration reaches both peers

- **WHEN** an exact signed integration contains a merge commit and passes the
  declared proof and source checks
- **THEN** both peers accept the same commit graph without squashing, rewriting
  accepted history, or bypassing the required checks
- **AND THEN** publication is verified through each exact ref and actual source
  jobs.

#### Scenario: The decided rewrite reaches a peer

- **WHEN** the rewrite is published to GitLab or GitHub
- **THEN** each new commit has its original's tree, author, committer and
  dates, its message without the line "Generated with Claude Code" and the
  blank line above it, and the counterparts of its original's parents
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

#### Scenario: A recreated tag is qualified

- **WHEN** a recreated tag is published
- **THEN** it is qualified by its commit having the same tree as the commit its
  original named, instead of new source jobs at that commit
- **AND THEN** the source jobs that the tag push starts, which run the CI
  definition in that tag's commit, are recorded in the Change that follows the
  rewrite but not required.

#### Scenario: A replaced commit is cited

- **WHEN** the rewrite has been published
- **THEN** before the next edition is released, the accepted branch tracks a map
  from each replaced commit to its counterpart
- **AND THEN** a citation of a replaced commit resolves through that map.

#### Scenario: The rewrite would change more than the line

- **WHEN** a new commit would differ from its original in anything but that
  line, the blank line above it, its parents' ids and its signature, or a
  recreated tag in its name or message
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

## REMOVED Requirements

### Requirement: Version identity follows SemVer compatibility

**Reason**: Replaced by "Versions follow the compatibility of the public surface". Installed ETHOS checks
that `VERSION` holds one strict SemVer value; the scenario on replacing shell commands with one entrypoint
is a finished migration, and the new scenario states its rule for any command.
**Migration**: None.

### Requirement: Hosted documentation verification begins from a Git checkout

**Reason**: Installed ETHOS's CI model generates every job, checkout first, from the parameters in
`.config/ci/verification.toml`, and its projection check refuses CI files that differ from them. Its
evidence rules join "An edition is released on a Forge by that Forge's own evidence".
**Migration**: None; the declaration and installed ETHOS keep the behavior.

### Requirement: Changelog structure follows Keep a Changelog

**Reason**: Installed ETHOS checks the Changelog's format and version identity, and refuses a tag whose
version or Changelog entry disagrees with its source. "Unique normative owner" keeps the duty-change
record.
**Migration**: None; the change and release steps in Contributing keep the procedure.

### Requirement: Release operations are reproducible from the contributor route

**Reason**: Its evidence rules join "An edition is released on a Forge by that Forge's own evidence";
Contributing holds the procedure.
**Migration**: None; "Publish a release" in Contributing keeps the steps.

### Requirement: Remote download retention is bounded and truthful

**Reason**: It governs a maintainer's cleanup of superseded downloads, which Contributing describes, and
records the withdrawal of downloads from editions before 8.0.0, a finished migration.
**Migration**: Release step 4 in Contributing attaches no download or bundle and keeps withdrawn
downloads withdrawn; "Retire superseded downloads" also asks that the next edition's Changelog record a
withdrawal.

### Requirement: Per-Forge runner isolation protects source verification

**Reason**: Its isolation promise becomes "Review and protected CI are isolated" in `verification`. The
runner label, tags and platform are parameters in `.config/ci/verification.toml`; the Runners' access
levels and the admission test move to Contributing. The scenario that said the projection check refuses a
declared Linux job or a Runner tag shared by review and protected jobs is not true: installed ETHOS's
CI model accepts such a declaration, and the projection check refuses only CI files that differ from it.
That scenario leaves. The scenario that described the
private peer's transport leaves; Contributing keeps its rule.
**Migration**: "CI and runners" in Contributing holds the admission steps.

### Requirement: Release identity binds VERSION, the Changelog, and the signed tag

**Reason**: Installed ETHOS admits only a signed annotated tag that matches `VERSION` and has its
Changelog entry. Its rule that a heading alone establishes no release joins "An edition is released on a
Forge by that Forge's own evidence".
**Migration**: None; installed ETHOS keeps the check.

### Requirement: Source-event tag routes match the release family

**Reason**: Installed ETHOS's CI model sets the source-event rules for release tags, and
`.ethos/release.toml` declares the tag pattern.
**Migration**: None; installed ETHOS and the declaration keep the behavior.
