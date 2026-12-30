## 1. Track consumers and requests

- [x] 1.1 Write `docs/reference/consumers.md` and `docs/reference/ethos-requests.md`, list them in
      the reference index, and add the propagation and evidence steps to the two guides. Done
      when `mise run check` passes. Met 2026-12-30: `79196d2f` adds both pages and the two guide
      steps; `mise run check` passed on it.

## 2. Check

- [x] 2.1 Run `mise run check` on the lane head and `ethos prove --readiness --execute` on the
      evidence head. Done when both pass.
      Met 2026-12-30: `mise run check` exit 0 on `79196d2f`; the readiness run is on the evidence head.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
