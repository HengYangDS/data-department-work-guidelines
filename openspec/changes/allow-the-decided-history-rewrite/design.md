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
`git cat-file` and `git log --format`). Both Forges run their source jobs on pushes of `dev`,
`main` and `v*` tags (`.github/workflows/ci.yml`, `.gitlab-ci.yml`). Neither Forge's Releases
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
keeps what it protects during retirement, and leaves the general rule to D2's requirement, so no
second exception is needed.

### D4. Rules scoped to another procedure stay as they are

`CONTRIBUTING.md`'s "Never recreate the tag." and the governance page's "rewrite the published
tag" concern synchronizing an edition to a returning peer. "preserve immutable tags" concerns lane
retirement, and "Do not delete a signed tag" download retirement. The rewrite is none of these.
`CONTRIBUTING.md` names the exception once, where "Publish a release" says what the route is not
for, instead of at each line.

### D5. Tree identity stands in for re-qualifying each recreated tag

The release rules require source jobs at a release-cut commit before its tag is first signed. Each
recreated tag's commit has the same tree as one that passed those jobs, and the exception refuses
any other difference. The requirement therefore asks for the declared source jobs at the new heads
of `dev` and `main`, and for the tree check at each tag. Pushing the 16 tags also starts source
jobs on both Forges under their current triggers; their results are observed, not required.

### D6. The commit map is tracked after the rewrite

Archived Changes are historical text and keep their commit ids. A map from each replaced commit to
its counterpart lets those ids resolve; it can only exist after the rewrite, so a later Change tracks
it and checks the result against the requirement. Its location is that Change's choice.

## Risks / Trade-offs

- [A Forge removes a Release when its tag is deleted] → The requirement asks each Release of a
  recreated tag to keep its original notes; the operator restores them from the Forge's record
  read before the rewrite.
- [Clones made before the rewrite diverge] → The Changelog entry tells readers to clone again or
  reset to a Forge's `dev`.
- [The film repositories pin the `v8.0.0` commit `b9da15d3` by full id] → Their owners move the
  pins in the same batch; this Change does not touch them.
- [GitLab starts one guest pipeline per pushed tag, 18 with `dev` and `main`] → Host admission
  governs them; the operator holds a ticket for them.
- Trade-off: one force push of `dev` and `main` per Forge, and 16 recreated tags, in exchange for
  commit messages without the agent line. Any later rewrite needs its own decision.

## Migration Plan

This Change lands on `dev` first. The ETHOS product then rewrites and publishes, and a later Change
tracks the commit map and checks the result. Before the rewrite is published, rolling back is
reverting this Change. After it, the original objects survive only in local clones and the
operator's backups, so the old history can be restored only from those.
