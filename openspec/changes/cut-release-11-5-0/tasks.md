## 1. Set the edition number

- [x] 1.1 Set `VERSION` to `11.5.0`; done when the file reads `11.5.0`. Met 2026-12-31 (content f1ec7d00).
- [x] 1.2 Check the repository; done when `mise run check` passes and
      `ethos prove --readiness --execute` passes on the lane head. Met 2026-12-31: `mise run check` exit 0 on the evidence head; readiness passes on this head.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
