## 1. Move rules to their owners

- [x] 1.1 Move the consumer-migration and use-admission rule sentences into body sections of
      `docs/governance/data.md`, the failed-run rule into `docs/governance/decide.md`, and point the
      task-map route at the new section. Done when every moved duty has a body owner and the
      examples state no rule. Met 2026-12-30: `dfc4b831` moves the sentences and adds the
      historical-availability and join-comparison rules to the body.
- [x] 1.2 Split the verification requirement in the Change's spec delta, and fix the charter,
      SECURITY, CONTRIBUTING, gate-registry, guide and config statements named in the proposal.
      Done when `openspec validate --strict` passes and each statement links its owner.
      Met 2026-12-30: same commit; `openspec validate --strict` passed.

## 2. Check

- [x] 2.1 Run `mise run check` on the lane head, `ethos prove --readiness --execute` on the
      evidence head, and the `spec-aligner` comparison. Done when all three pass and the aligner
      reports no material drift.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
