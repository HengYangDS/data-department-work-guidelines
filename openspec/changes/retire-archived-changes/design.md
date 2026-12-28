## Context

At `893096cd` the tree holds 79 archived Changes under `openspec/changes/archive/`, 334 tracked
files and 856,394 bytes, dated 2026-12-01 to 2026-12-28. The repository owner asked on 2026-12-28
to delete them. On 2026-12-01 the Change `retire-archives-before-december` (`58af85f8`) removed the
81 archived Changes dated before that day in the same way, and recorded in the Changelog that each
remains in Git history.

## Goals / Non-Goals

**Goals:**

- `openspec/changes/archive/` holds no archived Change from before this Change.
- Every current citation of an archived path still resolves at the commit it names.
- The removal is recorded once under `Unreleased` in the Changelog.

**Non-Goals:**

- Setting a retention rule for later archives.
- Changing any decision record, specification, gate or profile.
- Rewriting history: Git history keeps every removed file.

## Decisions

### 1. Remove every directory under `openspec/changes/archive/`

The 79 directories are all the archived Changes at the lane base; none is referenced by a relative
link from a current document. Removing them uses `git rm -r`, so Git history keeps the bytes and
links to a full commit still resolve.

### 2. Keep commit-pinned citations as they are

DR-0004 and DR-0005 cite archived files through `blob/<commit>/…` URLs; DR-0010 cites a path at
`0ba803ea` and records that the file was retired at `58af85f8`; the Changelog mentions archived
Changes as history. None needs editing.

### 3. Archiving this Change leaves its own copy

When this Change is archived, ETHOS writes its copy under
`openspec/changes/archive/2026-12-28-retire-archived-changes/`, as for every archived Change. That
copy is not part of this removal.

## Risks / Trade-offs

- A reader who enters an archived path at the latest commit finds nothing; the citation rules ask
  for a full commit for a file no longer in the tree, and each citation already names one.
- The repository loses the convenience browsing of recent archived Changes; Git history keeps
  them.
