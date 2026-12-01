---
subject: data-department-work-guidelines:DR-0006-decided-history-rewrite
role: decision
state: canonical
decision_id: DR-0006
decision_status: accepted
decision_date: 2026-12-01
relations:
  canonical_for: the one rewrite of published history and release tags
---

# DR-0006: One Rewrite of Published History (Accepted)

## Context

On 2026-12-01 the repository owner decided that the commit history of the owner's repositories
should carry no agent traces: no agent co-authors, no bot identities, and no line
`Generated with Claude Code` in commit messages. Here the decision reaches only that line, which
ends 73 commit messages on `dev`, written from 2026-10-23 to 2026-11-04. Removing it gives new ids
to 290 of the 1,008 commits on `dev` and needs 16 signed release tags, `v8.0.0` to `v10.3.0`,
recreated on the new commits. The repository's rules promised readers that published history and
release tags never change, and the film repositories rely on that promise by pinning a release
commit by its full id. The owner had to choose whether to break the promise once or to change it.

## Decision

Allow this one rewrite as a recorded exception, and keep the promise for everything else. The
requirement
[Published history changes only by the recorded decision](../../openspec/specs/repository-governance/spec.md)
owns its conditions: the rewrite removes only that line and re-signs, every commit keeps its tree,
author, committer and dates, every tag keeps its name and message, and a tracked map leads from
each replaced commit to its counterpart. The owner chose the exception because this is a single
clean-up with no second rewrite in sight, and the promise of fixed tags is what makes a release
citable.

## Alternatives Rejected

- A standing rule that lets the owner order a rewrite at any time would spare a later decision
  record and Change, but readers could then never rely on a tag or commit id staying put.
- Leaving this repository's history unchanged would keep the promise intact, but the owner decided
  that the line goes from every repository that carries it, this one included.

## Consequences and Boundary

Citations of the old commit ids, in archived Changes here and in other repositories, resolve only
through the map. Clones made before the rewrite diverge from both Forges and must be cloned again or
reset. Release notes stay as they were. The shared ETHOS product carries out the rewrite under its
own governance; this record and its requirement set only what the result must keep. A later rewrite
of any kind needs its own decision record and Change.

## Evidence and Revisit

The owner chose "re-sign and remove agent traces, including that line" from three options put to
him on 2026-12-01, and then the recorded exception over a standing rule. The counts come from Git
at `3f9ee3aa`, the head of `dev` before the rewrite. Revisit if another rewrite of published
history is proposed, or if the rewrite's result does not meet the requirement's conditions.
