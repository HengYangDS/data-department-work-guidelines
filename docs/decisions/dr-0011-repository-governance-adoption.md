---
subject: data-department-work-guidelines:decision:repository-governance-adoption
role: decision
state: canonical
decision_id: DR-0011
decision_status: superseded
date: 2026-07-12
relations:
  current_owner: ../../openspec/config.yaml
  superseded_by: DR-0004
  formerly: DR-0004-ethos-adoption
  restored_from: 0acb107d132773b03dd89d1774a7306463c1bfc4:docs/decisions/accepted/DR-0004-ethos-adoption.md
---

# DR-0011: ETHOS Adoption

> Superseded by [DR-0004](dr-0004-official-lifecycle.md) on 2026-09-25. This record no longer
> governs.

**Purpose:** Local ETHOS adoption for the repository's change, evidence and publication
boundaries.

**Normalized:** 2026-07-17; this pass corrected only the record and the governance structure, and
**does not retroactively claim that the original decision went through the OpenSpec lifecycle**.

**See also:** ETHOS governance (`0acb107d132773b03dd89d1774a7306463c1bfc4:docs/governance/ethos.md`),
persistent evidence (`0acb107d132773b03dd89d1774a7306463c1bfc4:docs/evidence/README.md`).

## Context

> Superseded by [DR-0004](dr-0004-official-lifecycle.md) on 2026-09-25. This record no longer
> governs.

Document quality scripts and manual branch operations cannot link change ownership, the candidate
train, proof, completion claims and publication boundaries into a checkable closed loop. The
repository needs to govern its own changes and evidence, but must not turn governance documents
into a second set of team guidelines, nor mistake remote reachability for local completion.

## Decision

> Superseded by [DR-0004](dr-0004-official-lifecycle.md) on 2026-09-25. This record no longer
> governs.

Adopt this repository as a documentation ETHOS adopter:

- Keep `guidelines.md` as the single source of fact for the rules;
- Adopt the local loop dev → candidate/dev → work/\*;
- Use Markdown format, lint, links and anchors, and Mermaid rendering as the documentation-native
  proof;
- Use repository-bound adapters and portable hooks so that the ETHOS implementation repository is
  not mistaken for a governed object;
- Adopt a three-layer publication model: local verification and installation, GitLab for the
  organization's main publication, and GitHub as an independent complete mirror and CI/CD; remote
  configuration does not replace the independent evidence of GitHub refs, CI or releases.

Later material governance, specification, proof, decision-topology and authority changes must go
through the official OpenSpec lifecycle; the corrective Change created on 2026-07-17 is the first
verifiable carrier of that constraint. The ETHOS-owned material-path companion connects scope
binding into lane prewrite, a plan over changed paths, and `prove`; the repository's additional
boundary
checks do not replace ETHOS's lifecycle, admission or archive mechanisms.

## Alternatives Rejected

> Superseded by [DR-0004](dr-0004-official-lifecycle.md) on 2026-09-25. This record no longer
> governs.

- **Keeping only document quality scripts and manual branch operations**: it cannot mechanically
  constrain ownership, evidence and completion claims;
- **Requiring everyone to call ETHOS product commands directly**: it confuses the run location
  with the audit object and harms portability;
- **Bringing remote or hosted state into the local definition of completion**: network and hosting
  projections should not block or forge local facts.

## Consequences and Boundary

> Superseded by [DR-0004](dr-0004-official-lifecycle.md) on 2026-09-25. This record no longer
> governs.

| Dimension    | Consequence                                                                    |
| ------------ | ------------------------------------------------------------------------------ |
| Adds         | Work Lanes, the candidate train, HEAD-bound proof, OpenSpec lifecycle, scope   |
|              | binding and repository-root binding.                                           |
| Removes      | Unowned tracked modifications, and the implicit assumption that the tool's run |
|              | location stands for the governed object.                                       |
| Keeps        | The separation of local closeout and dual-remote publication; team rules stay  |
|              | carried by `guidelines.md`.                                                    |
| Does not say | Local adopter adoption does not prove that any remote has been published, CI   |
|              | has run, rendering has passed, or the team has adopted it.                     |

## Evidence and Revisit

> Superseded by [DR-0004](dr-0004-official-lifecycle.md) on 2026-09-25. This record no longer
> governs.

- **Basis and implementation**: the repository governance profile, portable hooks, repository-bound
  adapters, persistent evidence and HEAD-bound local proof;
- **Not claimed**: ETHOS product internal migrations, shadow parity or remote publication are not
  counted in this repository's local completion conclusion;
- **Revisit trigger**: re-evaluate the adoption design when the repository-root binding fails, a
  Work Lane cannot protect writes, proof cannot bind the current HEAD, or a material governance
  change can still be committed while bypassing ETHOS's OpenSpec lifecycle.
