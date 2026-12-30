## 1. Update the declared supply

- [ ] 1.1 Set `[supply] mise_version` to `2026.12.21` in `.config/ci/verification.toml` and
      regenerate `.github/workflows/ci.yml` with `ethos lane project`. Done when the workflow's
      `version` line reads `2026.12.21` and `ethos lane project --check` passes.

## 2. Check

- [ ] 2.1 Run `mise run check` on the lane head and `ethos prove --readiness --execute` on the
      evidence head. Done when both pass.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
