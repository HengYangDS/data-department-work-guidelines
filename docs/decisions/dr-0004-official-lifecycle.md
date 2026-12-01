---
subject: data-department-work-guidelines:decision:official-lifecycle
role: decision
state: canonical
decision_id: DR-0004
decision_status: accepted
date: 2026-09-25
relations:
  current_owner: ../../openspec/specs/repository-governance/spec.md
---

# DR-0004: Official Change Lifecycle

## Context

Document checks and manual branch operations establish separate facts. They
cannot alone bind material intent, change ownership, authorization, proof, and
publication. Giving a method pack, dated report, or local script lifecycle
authority leaves competing answers to who may change what and when it is done.

## Decision

Use one selected official OpenSpec Change for material intent, specifications,
and task progress. ETHOS governs Work Lanes, write admission, proof, acceptance,
and publication. Repository checks guard document quality and decision shape
within that boundary. Department working rules retain their own authority.

## Alternatives Rejected

- A repository-private lifecycle could combine local checks and Git operations,
  but would duplicate the product's ownership, proof, and transition contracts.
- A method-pack plan, dated DR, claim, or private scope list can describe work;
  treating it as the Change would give that description competing authority.
- A mirror-only publication model would simplify delivery, but could not
  establish each Forge's independent source, CI, Release, and distribution.

## Consequences and Boundary

The repository depends on the installed product for admission and must repair
product or adopter defects at their actual owner. Local check success cannot
substitute for a missing authorization or lifecycle result.

Source acceptance and delivery to the two Forges require separate observations.
GitLab remains the organization release plane; GitHub has an independent
complete repository and CI/CD plane. Candidate and work branches remain local.
The [repository-governance requirements](../../openspec/specs/repository-governance/spec.md)
own publishable refs, the [publication requirements](../../openspec/specs/publication/spec.md)
runner boundaries, and the [gate registry](../../system/gates.toml) default gates. The
[contributor route](../../CONTRIBUTING.md) owns procedures; the native
[profile](../../.ethos/profile.toml) owns its actual fields. Completed Changes
explain earlier decisions, not current configuration.

## Evidence and Revisit

The adoption repair ([GitLab][adoption-gitlab] · [GitHub][adoption-github])
records the separation of decision rationale, methods, and Change authority. The
English and release-truth correction
([GitLab][english-gitlab] · [GitHub][english-github])
reaffirms that boundary without claiming the original adoption followed a later
lifecycle. Both links identify exact historical sources, not the current
product or repository state.
These records explain the choice, not current product behavior or
remote delivery. The [contributor route](../../CONTRIBUTING.md) leads to the owners of the
current rules.
The repository owner owns this decision; until 2026-12-01 the record named no
one.

Revisit the product and adopter boundary if the official mechanism cannot bind
material changes or completion claims. A defect needs an explicit authorized
repair, not a permanent private lifecycle.

[adoption-gitlab]: http://4358705e2986f0965a8d07ee6cfb92c7.af4b8a395b3e1851cc5b82d01d654646.private-peer.invalid/-/blob/c8599ce9c91ed5f988abd6b3f3011ac94430283d/openspec/changes/archive/2026-07-18-adoption-lifecycle-repair/design.md
[adoption-github]: https://github.com/HengYangDS/data-department-work-guidelines/blob/c8599ce9c91ed5f988abd6b3f3011ac94430283d/openspec/changes/archive/2026-07-18-adoption-lifecycle-repair/design.md
[english-gitlab]: http://4358705e2986f0965a8d07ee6cfb92c7.af4b8a395b3e1851cc5b82d01d654646.private-peer.invalid/-/blob/c8599ce9c91ed5f988abd6b3f3011ac94430283d/openspec/changes/archive/2026-09-25-ddwg-english-release-truth/design.md
[english-github]: https://github.com/HengYangDS/data-department-work-guidelines/blob/c8599ce9c91ed5f988abd6b3f3011ac94430283d/openspec/changes/archive/2026-09-25-ddwg-english-release-truth/design.md
