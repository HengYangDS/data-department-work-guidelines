# Design

## Context

See proposal.md for why. The rules that the rewrite meets today, read at `3f9ee3aa`:

- `openspec/specs/repository-governance/spec.md`, "Publication peers preserve the governed commit
  graph": accepted parent provenance is not rewritten, and force pushes and deletions of `dev` and
  `main` stay prohibited.
- `openspec/specs/publication/spec.md`, "Remote download retention is bounded and truthful": signed
  tags, source, original release notes and historical acceptance evidence are not rewritten or
  deleted.
- `docs/governance/change-and-release.md`, "Source, Two Forges, and Actual Use": do not rewrite
  accepted history to satisfy a peer, and forbid force pushes and deletions.
- `CONTRIBUTING.md`, "Publish a release": the route is not for recreating an earlier tag, and the
  GitLab synchronization step ends "Never recreate the tag."

Every one of the 16 tags is an annotated tag whose message is `Release vX.Y.Z`, and every commit on
`dev` has the same author and committer and a good signature, none with a co-author line (read with
`git cat-file` and `git log --format`). In each of the 73 messages the line is the last one, after a
blank line. Both Forges start source jobs on pushes of `dev`, `main` and `v*` tags, and a push runs
the CI definition in the pushed commit; GitLab runs its tag job only for protected refs, and
`.ethos/release.toml` declares `v*` tags protected. The CI definitions changed by 11 insertions and
139 deletions between `v8.0.0` and `3f9ee3aa` (`git diff --shortstat`). Neither Forge's Releases
carry a download (read through each Forge's API on 2026-12-01).

## Goals / Non-Goals

**Goals:**

- The rules allow exactly the rewrite that the owner decided, and say what it must keep, so that
  its result can be checked against them.
- Everything else about published history stays as strict as before.

**Non-Goals:**

- Carrying out the rewrite. The shared ETHOS product owns history repair under "DDWG selects native
  source and branch parameters"; this repository sets only the conditions its result must meet.
- Changing any tracked file's content, including archived Changes that cite replaced commits.

## Decisions

### D1. The requirement owns the conditions; the decision record owns the reason

The conditions are behavior that a reviewer can check against the result, so they belong in a
specification requirement with scenarios. DR-0006 records why the owner chose an exception and what
it costs, and links to that requirement. The governance page and `CONTRIBUTING.md` each name the
exception once and link to it, so the conditions have one source.

Alternative: put the conditions in DR-0006 alone. Rejected because a decision record holds reasons,
not checks, and the requirement would then forbid what the record allows.

### D2. A new requirement, not a longer graph requirement

The graph requirement has 388 characters of its 500, and tags are not part of its subject. The new
requirement states the general rule for commits and tags with its single exception; the graph
requirement gains one sentence that points to it.

### D3. Scope the retention sentence instead of adding a second exception

The retention requirement's prohibition sits inside the rules for retiring downloads, and its
scenarios all concern retirement. Saying that retirement does not rewrite or delete those records
keeps what it protects during retirement. The general rule for the same records, signed tags,
original Release notes and acceptance evidence, moves to D2's requirement beside its one exception,
so no second exception is needed and nothing loses its protection.

### D4. Rules scoped to another procedure stay as they are

`CONTRIBUTING.md`'s "Never recreate the tag." and the governance page's "rewrite the published
tag" concern synchronizing an edition to a returning peer. "preserve immutable tags" concerns lane
retirement, and "Do not delete a signed tag" download retirement. The rewrite is none of these.
`CONTRIBUTING.md` names the exception once, where "Publish a release" says what the route is not
for, instead of at each line.

### D5. Tree identity stands in for re-qualifying each recreated tag

Two publication requirements keep a peer's claim open while its source jobs are unobserved and
require those jobs at a release-cut commit before its tag is first created (proposal, Modified
Capabilities); each gains a pointer to the exception, as the graph requirement does.
A recreated tag's commit has the same tree as the commit its original named, and the exception
refuses any other difference, so the scenario "A recreated tag is qualified" qualifies it by that
tree instead. The declared source jobs are still required at the new heads of `dev` and `main`.
Pushing a tag starts that tag's jobs with the CI definition in its own commit, which for older tags
differs from today's and may fail on today's runners; those results are recorded, not required.

Alternative: require each tag's jobs to pass. Rejected because a failure would come from an old CI
definition meeting today's runners, not from the content, which is unchanged, and the release could
not be repaired without changing a tagged tree.

### D6. The commit map is tracked after the rewrite, before the next edition

Archived Changes are historical text and keep their commit ids. A map from each replaced commit to
its counterpart lets those ids resolve; it can only exist after the rewrite, so a later Change
tracks it and checks the result against the requirement. The requirement asks for it before the next
edition, so that no release cites history whose old ids cannot be resolved. Its location is that
Change's choice.

### D7. Protection and pins are conditions of the result

Lifting protection and moving pins in other repositories are steps of the rewrite, which the ETHOS
product owns. The requirement states them as conditions of what is published: protection of `dev`,
`main` and `v*` tags is back and re-read on each peer, and every full-id pin of a replaced commit
has moved in the same batch. Pins are the set the operator's search
finds before the batch, which includes the two film repositories; archived text that cites a
replaced commit is not a pin and resolves through the map. The requirement does not say how the
operator does either step.

## Risks / Trade-offs

- [A Forge removes a Release when its tag is deleted] → The requirement asks each Release of a
  recreated tag to keep its original notes; the operator restores them from the Forge's record
  read before the rewrite.
- [Clones made before the rewrite diverge] → The Changelog entry tells readers to clone again or
  reset to a Forge's `dev`.
- [A repository that pins a replaced commit is missed] → The film repositories `ddwg-film` and
  `ddwg-essentials-film` pin the `v8.0.0` commit `b9da15d3`; the operator searches the owner's other
  repositories for full ids of replaced commits before the batch.
- [Tag protection is lifted and a tag push then runs no GitLab job] → GitLab's tag job runs only
  for protected refs; protection is restored before the tags are pushed, or their jobs run again.
- [GitLab starts one guest pipeline per pushed ref, 18 for 16 tags, `dev` and `main`] → Host
  admission governs them; the operator holds a ticket for them.
- Trade-off: one force push of `dev` and `main` per Forge, and 16 recreated tags, in exchange for
  commit messages without the agent line. Any later rewrite needs its own decision.

## Migration Plan

This Change lands on `dev` first. The ETHOS product then rewrites and publishes, and a later Change
tracks the commit map and checks the result. Before the rewrite is published, rolling back is
reverting this Change. After it, the repository relies only on local clones and the operator's
backups to restore the old history; whatever a Forge keeps of unreachable objects is not counted
on.
