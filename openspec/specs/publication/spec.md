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

- **WHEN** a Change moves a page or section that a stable route reaches
- **THEN** the Change updates the incoming links in the same edit, and the old
  path keeps no pointer page, because a current surface carries no locator page
- **AND** the Changelog lists the moved paths and anchors
- **AND THEN** the move alone does not take a major increment; a citation names
  a signed release tag, where the page remains at its earlier path.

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
  a recorded exception" allows is published
- **THEN** it is qualified as the records that set that exception say, not by
  source jobs before its creation.

### Requirement: Citations name a signed release tag

The repository's public entry SHALL tell readers and projects that use or cite an
exact edition to name its signed release tag, not a commit or a branch.

#### Scenario: A project cites the guidelines

- **WHEN** a project records which edition of the guidelines it follows
- **THEN** the repository's public entry tells it to name the edition's signed
  release tag.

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
