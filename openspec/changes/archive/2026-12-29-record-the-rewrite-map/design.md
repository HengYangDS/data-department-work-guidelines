# Design

## Context

The rewrite DR-0006 records is complete: the rebuild applied at `8ebe79c3`, and the recreated
history was published to both new Forge projects on 2026-12-28 14:31. `commit-map.json` in
`build/evidence/dr0024-rewrite-prep/` holds what ETHOS's attestation recorded for the rebuild
record `rebuild:remove-generated-line-from-history`: 1,326 commit pairs and 60 refs (55 tag
objects, `dev`, `main`, `candidate/dev` and local-only refs), issued 2026-12-26T12:15:22Z under
attestation `3e0b468f…`, beside a `coordinates` block with this machine's paths. The last list
read from the old projects on 2026-12-26 (`forge-recreate-20261226/old-projects-last-list.json`)
holds 349 GitHub runs, 8 GitHub pull requests, 301 GitLab pipelines and 7 GitLab merge requests,
with attempts and without a private peer identity.

The accepted branch tracks neither yet. DR-0006, as DR-0010 and DR-0013 amend it, requires both
before the next edition is released.

## Goals / Non-Goals

**Goals:**

- The accepted branch tracks the replacement map and the old-project list in a form a reader
  can resolve an id against, with the source of the data.

**Non-Goals:**

- Another rewrite, a new decision, or a change to any rule.
- Moving pins in other repositories; deleting the originals copy.

## Decisions

### 1. The map and the list live in `docs/reference/` as JSON

`docs/reference/rewrite-map.json` holds the attestation's `attestation_id`, `subject`, `issued_at`,
`source`, `pairs` and `refs`. The `coordinates` block leaves: it carries this machine's absolute
paths and adds nothing a reader resolves a citation with. Each `pairs` key is a replaced commit
id and its value the counterpart; `refs` maps each ref name to its old and new id (for the 55
tags, the tag object ids; a zero new id marks a ref the rebuild did not carry).

`docs/reference/old-projects.json` holds the last list as read on 2026-12-26: `source`,
`github_runs` (number, id, commit, date, branch, event, result, attempts), `github_pulls`
(number, commit, date, state, merged, `merged_at`, `closed_at`), `gitlab_pipelines` (number, id,
commit, date, ref, source, result) and `gitlab_merge_requests` (number, commit, date, state,
`merged_at`). No entry carries a private peer identity; a 2026-12-29 read found none.

### 2. A reference page explains them

`docs/reference/rewrite-map.md` (role reference) states what the two files hold, how a citation
of a replaced commit resolves, the source and date of each, and the boundary: the map records
the one rewrite, not any later commit. `docs/reference/README.md` is the directory's index, and
the task map links it.

### 3. The recreated tags' source jobs are recorded

DR-0010's condition that the source jobs a recreated tag's push starts are recorded but not
required: read on 2026-12-29, GitHub has no run on a `v*` branch and the GitLab project has
8 pipelines and none on a tag. The Change tasks hold that reading.

### 4. Live citations resolve through the map

The rebuilt blobs name counterparts where the original quoted an original id (DR-0010). A
tracked file that still names a replaced id resolves through the map; the Change verifies that
every such token is a key of `pairs` or a tag in `refs`.

## Risks / Trade-offs

- Two JSON files (140 kB and 186 kB) enter the tree; each is one attestation or one read rather
  than maintained text, so the formatter alone formats it.
- A reader of the map alone needs the reference page to read the refs list.
