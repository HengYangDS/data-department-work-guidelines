## 1. Update the declared supply

- [x] 1.1 Set `[supply] mise_version` to `2026.12.21` in `.config/ci/verification.toml` and
      regenerate `.github/workflows/ci.yml` with `ethos lane project`. Done when the workflow's
      `version` line reads `2026.12.21` and `ethos lane project --check` passes.
      Met 2026-12-30: `f811446c` changes both files, the workflow's `version` reads `2026.12.21`, and
      `mise run check` passed on it.

## 2. Check

- [x] 2.1 Run `mise run check` on the lane head and `ethos prove --readiness --execute` on the
      evidence head. Done when both pass.
      Met 2026-12-30: `mise run check` exit 0 on `f811446c`; the readiness run is on the evidence head.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
