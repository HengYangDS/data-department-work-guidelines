# Design

## Context

See [proposal.md](proposal.md). Read on 2026-12-23 by each Forge's own interface:

- GitHub, public: 340 workflow runs with 363 artifacts, 8 pull requests, 52 Releases without
  assets, 9 labels, protection of `dev` and `main`, and one tag ruleset. It has no variable,
  secret, environment, runner, hook or key.
- GitLab, private: 297 pipelines, 7 merge requests and 52 Releases, 51 of them with evidence that
  GitLab attached.
- The refs that the rewrite moves do not reach every commit that the old projects hold. The copy of
  the originals lacked the head of pull request 7, `6dd714fc`, and two commits that only runs name,
  `0c581d56` and `afcda906`. It now holds every head that a branch, tag, request, run or pipeline
  of either project names.
- ETHOS's rebuild has no apply yet, so this Change publishes and deletes nothing.

## Goals / Non-Goals

**Goals:**

- The requirement allows the two deletions, and no sequence that meets it loses a commit, a
  Release or the record of what ran.
- A reader can still find what an old run or pipeline showed for a commit.

**Non-Goals:**

- No deletion, no project creation, and no description of ETHOS's mechanism in the requirement.

## Decisions

### D1. The deletion is the last step, on both Forges

The order follows the run that ETHOS's design gives an adopter, read on 2026-12-23. Its apply is
not built yet, so the requirement states only the conditions and not these steps.

1. The copy of the originals is refreshed, checked against every head that the old projects hold,
   copied to a second device and restored there. The rewrite is rehearsed on a copy, applied and
   proved. This comes before the rename, because the apply reads both old projects under their old
   names.
2. On each Forge the old project is renamed and made private, and its runs and schedules are
   switched off. A new project is created under the old name, empty, with runs and immutable
   releases off. A Forge leads the old address to the renamed project until the new one has it, so
   ETHOS will refuse a project that is not empty.
3. The rewrite is published. The Releases, settings and protections are restored. GitLab's Runners,
   which are locked to the old project, are unlocked and assigned to the new one.
4. Runs are switched on. That starts nothing for refs already pushed, so the source jobs of `dev`
   and `main` are started by hand on both Forges and have to pass. For the same reason the tag
   pushes start no jobs, and the Change that follows records that. Then everything is read back on
   both Forges.
5. The list of runs, pipelines and requests is taken for the last time. The owner is asked for each
   old project, by its number on the Forge, since its old name now belongs to the new one. On
   approval it is deleted.

Before the first deletion the way back is open: the new projects are moved aside, the old ones get
their names back, and ETHOS rolls the rewrite back. The rollback reads both peers and needs every
ref at its rebuilt value. So neither old project goes before both new ones are verified, and
nothing else lands until the owner has decided on both old projects.

### D2. The owner approves each deletion, or keeps the project private

The owner settled the method, not a deletion, and the charter asks for explicit authorization of an
irreversible act. The options put to the owner did not include one: an old project that stays
private loses no evidence and shows nothing to the public. It is therefore named with each
approval, together with the losses of that day. The requirement says "may be deleted", so either
answer meets it.

### D3. A list keeps the record

Runs and pipelines show whether a commit passed its checks. Their logs go with the project, but
their number, commit, date and results fit in a list. GitHub shows only the last result of a run:
all 340 read as passed, while 28 of them had failed 41 times before. The list therefore holds every
attempt. It is complete before the deletion, in the copy of the originals, because it cannot be
made afterwards. It lands on `dev` later, beside the commit map, because anything that lands
earlier closes the rollback. The repository is public and one merge request names the private host
in its text, so the list holds no title or description.

### D4. DR-0013 updates DR-0010

DR-0010 says that everything else in DR-0006 and DR-0008 stands, the protections included. That
sentence gets the mark, because evidence that the requirement protected may now be deleted. The
other records stay true.

### D5. The requirement names the first and the last record

Strict validation limits a requirement's text to 500 characters, and a list of all four records
passes it. DR-0013 names the ones between.

## Risks / Trade-offs

- [GitHub refuses the old name to the new project] → its documentation allows that for a
  transferred public repository with 100 or more clones in the week before, and this one had 804
  clones in two weeks. The old project then gets its name back, and nothing is lost.
- [A setting of an old project is missed] → every setting was read on 2026-12-23, and the old
  project still exists while the new one is compared with it.
- [ETHOS's apply cannot work in this order after all] → the requirement still forbids an earlier
  deletion, and the owner is asked again.
- [A Release becomes immutable, and its tag name can then never be used again on GitHub] → all 52
  were mutable and the setting was off on 2026-12-23; it stays off until the new project is read
  back.
- [A deletion was wrong] → GitHub documents 90 days in which it can restore a repository without
  forks. The delay of this GitLab instance was not readable. No such period is cut short, and the
  name that the old project got in step 2 stays unused until it is over. It is a last resort, not a
  condition.

## Migration Plan

Until the first deletion a later record can withdraw this Change. After it, only a Forge's own
restore brings the old project back, and only for a time.
