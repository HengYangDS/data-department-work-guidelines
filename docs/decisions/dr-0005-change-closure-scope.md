---
subject: data-department-work-guidelines:decision:change-closure-scope
role: decision
state: canonical
decision_id: DR-0005
decision_status: accepted
date: 2026-10-24
relations:
  current_owner: ../../openspec/config.yaml
---

# DR-0005: Close a Change on Its Delivered Scope

## Context

The `native-document-quality` Change delivered the English guidance, the
original-duty review and most of the move to shared ETHOS maintenance, but 18
of its tasks could not finish. Seventeen wait on capabilities and places that
this repository cannot provide: public ETHOS supply for every declared
platform, including Windows ARM64; the shared release-history coverage that
release validation needs; hosted jobs and publication on both Forges while the
GitLab peer is unreachable; and acceptance by the AIGW and Proxy owners. The
remaining one is a local qualification that current work does not need. A
Change that cannot archive turns into a standing queue beside the work. On
2026-10-24 the repository owner directed that every open Change close and that
tasks waiting on an unavailable environment leave through a recorded decision
that says why and when they return.

## Decision

The repository closes a Change on its delivered scope rather than keeping it open for tasks its
environment cannot yet carry. The rule in force — the outcomes a task leaves by, the marks a
withdrawn task keeps, and the delta-merging rule — is in
[`openspec/config.yaml`](../../openspec/config.yaml) under `rules.tasks` and `rules.specs`.

## Alternatives Rejected

- Keeping the Change open until every environment exists would block its
  archive indefinitely and leave the task list as a second queue.
- Checking an unfinished task would claim delivery that did not happen.
- Deleting unfinished tasks would hide the plan and break the stable identities
  that history and evidence refer to.
- Merging every delta requirement would make the main specifications describe
  behavior or retirements that the repository has not delivered.

## Consequences and Boundary

The Change archives without publishing v8.0.0, without qualifying public ETHOS
supply and without hosted or peer acceptance. Those obligations return through
new Changes when their environments exist, and the prepared edition remains a
prepared edition. A withdrawal neither certifies nor revokes delivered work;
its evidence stays with its native owner. This decision covers this
repository's Changes; the shared product keeps its own closure decision.

## Evidence and Revisit

The archived Changes record each withdrawn task with its reason beside its
original text, in the task lists of
[`native-document-quality`][ndq-tasks], [`rebind-ethos-alpha-21`][alpha21-tasks]
and [`retire-maintenance-toolkit`][toolkit-tasks] at the full commit of `v10.3.0`, the
last edition that keeps them in its tree. On 2026-10-24 the ETHOS owner withdrew
public supply for every declared platform from ETHOS 0.2.0, which tasks 2.38 and
2.45.2 depend on, and the GitLab peer was unreachable. The repository owner
directed this closure, as Context records. Revisit when a new Change takes up
publication, when the shared product ships public supply for every declared
platform, or when a withdrawn task proves necessary for current work.

[ndq-tasks]: https://github.com/HengYangDS/data-department-work-guidelines/blob/0e8b96e30bff7219e57fc9e31cbaf677d24c8508/openspec/changes/archive/2026-10-24-native-document-quality/tasks.md
[alpha21-tasks]: https://github.com/HengYangDS/data-department-work-guidelines/blob/0e8b96e30bff7219e57fc9e31cbaf677d24c8508/openspec/changes/archive/2026-10-30-rebind-ethos-alpha-21/tasks.md
[toolkit-tasks]: https://github.com/HengYangDS/data-department-work-guidelines/blob/0e8b96e30bff7219e57fc9e31cbaf677d24c8508/openspec/changes/archive/2026-10-29-retire-maintenance-toolkit/tasks.md
