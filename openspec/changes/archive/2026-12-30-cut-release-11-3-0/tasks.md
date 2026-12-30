## 1. Set the edition number

- [x] 1.1 Set `VERSION` to `11.3.0`; done when the file reads `11.3.0`. (2026-12-30 on `7e77bfa2`: applied)
- [x] 1.2 Check the repository; done when `mise run check` passes and
      `ethos prove --readiness --execute` passes on the lane head. (2026-12-30: `mise run check` exit 0; readiness run on the evidence head.)

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
