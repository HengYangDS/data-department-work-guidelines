---
subject: data-department-work-guidelines:decision:recreate-forge-projects
role: decision
state: canonical
decision_id: DR-0013
decision_status: accepted
date: 2026-12-23
relations:
  current_owner: ../../openspec/specs/publication/spec.md
  updates: DR-0010
---

# DR-0013: The Rewritten History Goes into New Forge Projects

## Context

The rewrite that DR-0006 records replaces most published commits and every release tag. Published
in place, it would reach only the branches and tags of a Forge's project, and the rest of the
project would still show what it removes. GitHub's project is public. There the commits of old pull
requests stay readable, and the owner of a project cannot delete the refs that hold them. On
2026-12-23 seven of the eight pull requests carried a private peer identity, the address of the
private GitLab host, in their files. Two also reached messages with the line "Generated with Claude
Code", 45 and 60 of them. GitLab offers a cleanup after a rewrite, but its documentation says that
commit data can stay in its database.

New projects avoid this. Deleting the old ones, however, also ends the record of what ran in them,
and the requirement forbade the deletion of historical acceptance evidence.

## Decision

The rewritten history goes into a new project on each Forge, which takes the old project's name.
The old project is renamed and made private. It may be deleted only when the conditions of the
requirement hold and the repository owner has approved that deletion, separately for each Forge.
With each approval the owner can still choose to keep the old project private instead.

The requirement
[Published history changes only by the recorded decision](../../openspec/specs/publication/spec.md)
is amended to allow this and holds the conditions. Everything else that DR-0006, DR-0008, DR-0010
and DR-0012 say stands.

## Alternatives Rejected

- Rewriting both projects in place keeps every run, pipeline and request, but leaves the old
  commits readable in a public project. GitHub removes such refs only for sensitive data, and at
  its own judgement.
- A new project on GitHub only would keep GitLab's pipelines, since that project is private and has
  a cleanup of its own. It would leave whatever that cleanup misses.
- Deleting an old project before both new ones are verified would be quicker. A failure could then
  be undone only through a Forge's own restore, if at all.

## Consequences and Boundary

A deletion ends the old project's runs or pipelines with their logs and artifacts, its pull or
merge requests with their discussions, and the evidence that GitLab attached to its Releases. On
2026-12-23 there were 340 runs with 363 artifacts and 8 pull requests on GitHub, and 297 pipelines
and 7 merge requests on GitLab. What remains is a list that the accepted branch tracks beside the
commit map. Links to their pages stop working.

Release notes, settings and protections are restored in the new projects. A Release re-created on
GitHub gets a new publication date; the Changelog keeps the date of each edition. Copies that
others made before the rewrite stay with them, and their clones must be cloned again or reset, as
DR-0006 says. A copy of the originals stays with the maintainer until a later decision ends it.
This record approves no deletion.

## Evidence and Revisit

The repository owner chose on 2026-12-23 to re-create both projects, which includes deleting the
old ones, from three options that named the runs, pipelines and requests as lost. Keeping an old
project private was not among them. The names, the closing of the old projects, the order, the
conditions and the list come from the Change that adds this record, `recreate-forge-projects`. The
counts come from both Forges' own interfaces on that day. Revisit if ETHOS cannot publish the
rewrite into an empty project, or if the rewrite is abandoned or replaced.
