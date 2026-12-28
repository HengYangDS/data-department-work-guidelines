---
subject: data-department-work-guidelines:decision:decided-history-rewrite
role: decision
state: canonical
decision_id: DR-0006
decision_status: accepted
date: 2026-12-01
relations:
  current_owner: ../../openspec/specs/publication/spec.md
  updated_by:
    - DR-0008
    - DR-0010
    - DR-0014
---

# DR-0006: One Rewrite of Published History

## Context

On 2026-12-01 the repository owner decided that the commit history of the owner's repositories
should carry no agent traces: no agent co-authors, no bot identities, and no line "Generated with
Claude Code" in commit messages. Here the decision reaches only that line. (Replaced by
[DR-0010](dr-0010-amend-the-rewrite-exception.md).) Every commit on `dev` already has the owner as
author and committer and a good signature, and none has a co-author line; the line ends 73 commit
messages, written from 2026-10-23 to 2026-11-04. Removing it from the oldest gives new ids to that
commit and every later one: 290 of the 1,008 commits on `dev` when the owner decided, and the 16
signed release tags from `v8.0.0` to `v10.3.0`, which must be recreated on the new commits. (Added
to by [DR-0008](dr-0008-release-before-the-rewrite.md).) The repository's rules promised readers
that published history and release tags never change, and the film repositories rely on that promise
by pinning a release commit by its full id. The owner had to choose whether to break the promise
once or to change it.

## Decision

Allow this one rewrite as a recorded exception, and keep the promise for everything else. The
requirement
[Published history changes only by the recorded decision](../../openspec/specs/publication/spec.md)
sets what the rewrite must keep and how it is published. (Replaced by
[DR-0014](dr-0014-rewrite-conditions-in-the-records.md).) The option put to the owner rested on two
points: this is a single clean-up with no second rewrite in sight, and fixed tags are what make a
release citable.

## Alternatives Rejected

- A standing rule that lets the owner order a rewrite at any time would spare a later decision
  record and Change, but readers could then never rely on a tag or commit id staying put.
- Leaving this repository's history unchanged would keep the promise intact, but the owner decided
  that the line goes from every repository that carries it, this one included.

## Consequences and Boundary

Citations of the old commit ids, in archived Changes here and in other repositories, resolve only
through a map from each replaced commit to its counterpart. Clones made before the rewrite diverge
from both Forges and must be cloned again or reset. The shared ETHOS product carries out the
rewrite under its own governance; this record and its requirement set only what the result must
keep and how it is published. (Replaced by
[DR-0014](dr-0014-rewrite-conditions-in-the-records.md).) A later rewrite of any kind needs its own decision record and Change.

## Evidence and Revisit

The owner chose "re-sign and remove agent traces, including that line" from three options put on
2026-12-01, and then the recorded exception over a standing rule. The counts come from Git at
`dfc2f009`, the head of `dev` when the owner decided; after the rewrite that id resolves through
the map. Revisit if another rewrite of published history is proposed, or if the rewrite's
result does not meet the requirement's conditions.
