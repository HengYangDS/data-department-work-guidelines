---
subject: data-department-work-guidelines:rewrite-map
role: reference
state: canonical
relations: {}
---

# Rewritten history map

The one history rewrite that [DR-0006](../decisions/dr-0006-decided-history-rewrite.md) records
was applied on 2026-12-28. Original commit and tag ids published before it were replaced; the
two files beside this page let a citation of an original id resolve.

- [`rewrite-map.json`](rewrite-map.json): the replacement map.
- [`old-projects.json`](old-projects.json): the records of the two old Forge projects, deleted
  on 2026-12-28 after the new projects were verified.

## `rewrite-map.json`

The `fields` object inside the file states what each key means. Resolve a citation of a replaced
commit by looking its id up in `pairs` and using the value. For a recreated tag, use the value in
`refs` under `refs/tags/<name>`.

## `old-projects.json`

The last list read from the old projects on 2026-12-26, before they were deleted. The `fields`
object inside the file names each list's fields and the two old project ids in `source`. Each
entry has its number, its commit and its date; no entry names a private peer identity. Links to
the old pages no longer work.

## Boundary

The map records the one rewrite DR-0006 allows. It says nothing about commits after it, and a
later rewrite would need its own decision record and Change.
