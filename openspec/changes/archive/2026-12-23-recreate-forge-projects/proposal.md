## Why

The rewrite of published history that [DR-0006][dr-0006] records was to be published in place, into
the existing project on each Forge. That would leave behind part of what the rewrite removes.
GitHub keeps the commits of old pull requests under refs that the owner of a project cannot delete,
and on 2026-12-23 seven of the eight carried a private peer identity in a public project. GitLab's
own cleanup may leave commit data in its database.

On the same day the repository owner chose to re-create both projects, from three options that
named the runs, pipelines and requests as lost. The requirement "Published history changes only by
the recorded decision" does not allow that. It forbids the deletion of historical acceptance
evidence, which the runs and pipelines of the old projects are, and its scenario "The decided
rewrite reaches a peer" describes a peer that lifts its protection while the rewrite runs.

## What Changes

- A new decision record, DR-0013, records the owner's choice. It updates DR-0010, whose marked
  sentence leads to it.
- The requirement "Published history changes only by the recorded decision" gains the scenario "The
  rewrite goes into a new project", which says when an old project may be deleted and what stays of
  its record. The scenario "The decided rewrite reaches a peer" no longer speaks of lifting
  protection, since a new project has none to lift. The requirement names DR-0006 and DR-0013, the
  first and the last record of the rewrite; DR-0013 names the others.
- The release guide names DR-0013, the index gains its row, and the Changelog records the change
  under `Unreleased`.

**BREAKING**: none. The one recorded exception allows the deletion of two Forge projects, under
conditions that this Change states.

Out of scope: any deletion, which the owner approves for each project when it is due; how ETHOS
publishes into a new project; the tracked list of runs and requests, which lands with the commit
map after the rewrite; publication and the Lane's retirement, which follow the landing as workflow.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `publication`: "Published history changes only by the recorded decision" in
  `openspec/specs/publication/spec.md` is restated whole with the edits above.

`openspec/specs` was searched for delete, protect, evidence, project and rewrite. In `publication`,
"An edition is released on a Forge by that Forge's own evidence" rests on source jobs at the
release-cut commit; its scenario for tags recreated in the rewrite already sends those tags to the
changed requirement, so it stays true. `verification` speaks of protected jobs and Runners, not of
a project's deletion.

## Duties

No work duty of members or Agents is added, altered or removed. The rules on the act are in the
charter. [Form follows risk](../../../../docs/charter.md#form-follows-risk) asks for a written
decision, explicit authorization, a way back, independent review and human acceptance where
something is deleted or cannot be undone.
[Stop and escalate](../../../../docs/charter.md#stop-and-escalate) stops an act that is irreversible
and lacks a recovery path. [Name the state](../../../../docs/deliver.md#name-the-state-not-the-effort)
governs what is reported. None changes, and the new scenario follows them.

## Impact

- `docs/decisions/`: DR-0013, one mark in DR-0010, and the index.
- `openspec/specs/publication/spec.md`, `docs/guides/publish-a-release.md` and `CHANGELOG.md`.
- After the rewrite, links to the old projects' runs, pipelines and requests stop working. No
  tracked file outside the archived Changes links to one.

[dr-0006]: ../../../../docs/decisions/dr-0006-decided-history-rewrite.md
