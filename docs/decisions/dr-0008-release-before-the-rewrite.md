---
subject: data-department-work-guidelines:decision:release-before-the-rewrite
role: decision
state: canonical
decision_id: DR-0008
decision_status: accepted
date: 2026-12-11
relations:
  current_owner: ../../CONTRIBUTING.md
  updates: DR-0006
---

# DR-0008: Release Before the Rewrite

## Context

On 2026-12-03 the department head chose that 11.0.0 waits for the rewrite DR-0006 records. That
rewrite is carried out by ETHOS, and its rebuild landing is not built: ETHOS's `dev` at
`f7426e47`, read on 2026-12-11, holds no active Change for it, and ETHOS estimated on 2026-12-03
that it comes after 0.2.0, earliest 2027-01-02. This repository had already set `VERSION` to
11.0.0 and left its notes under `Unreleased`, and its release steps said the next edition waits
until the accepted branch tracks the rewrite's commit map. DR-0006 named the sixteen tags
`v8.0.0` to `v10.3.0` as the ones the rewrite recreates, and an edition released before the
rewrite adds a seventeenth that the record did not name.

On 2026-12-11 the department head chose, among four routes put to him, to release 11.0.0 before
the rewrite rather than wait.

## Decision

The edition 11.0.0 is released before the rewrite. The rewrite's tag set is every release tag
published on the accepted branch before it runs: the sixteen from `v8.0.0` to `v10.3.0`, and
`v11.0.0`, which this decision places before the rewrite. The map from each replaced commit to its
counterpart is due before the first edition released after the rewrite; an edition released before
the rewrite waits for nothing. Everything else DR-0006 says stands.

## Alternatives Rejected

- Waiting for ETHOS's rebuild landing, as the choice of 2026-12-03 did, keeps the order DR-0006
  assumed, but leaves `dev` naming an untagged edition for weeks under a date this repository does
  not control.
- Rewriting the history here, outside ETHOS, would finish now, but DR-0006 names ETHOS as the
  executor, and the publication requirement allows no history move outside the recorded decision.
- Asking ETHOS to bring its second landing forward was put to the owner as a route. It displaces
  the work planned before 0.2.0's freeze, and the owner did not take it.

## Consequences and Boundary

The rewrite recreates one more tag and one more Release than DR-0006 named at acceptance, with the
same name, message and notes, and under the same signature conditions. A reader who pins
`v11.0.0`'s commit by id resolves it through the map once the rewrite publishes. Everything else
stands: the rewrite changes only the line "Generated with Claude Code" and the blank line above
it, commits keep their trees, authors, committers and dates, both Forges lift protection only
while it runs, and a later rewrite needs its own record. This record decides an order and a tag
set; the release steps stay with [Contributing](../../CONTRIBUTING.md#publish-a-release).

## Evidence and Revisit

The department head decided on 2026-12-11, answering the four routes put to him. The in-scope tags
were read on 2026-12-11 at `3049e147`, where Git listed sixteen tags from `v8.0.0` to `v10.3.0`;
`v11.0.0` enters the set when this decision's Change tags it. Revisit if the rewrite is abandoned
or replaced, or if an edition other than the first after the rewrite is released before its map
lands.
