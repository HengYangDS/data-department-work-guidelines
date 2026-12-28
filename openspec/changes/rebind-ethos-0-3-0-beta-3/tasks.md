## 1. Pin

- [ ] 1.1 Move `"github:HengYangDS/ethos"` in `.config/mise/config.toml` from 0.3.0-beta.2 to
      0.3.0-beta.3 and regenerate `.config/mise/mise.lock` with native `mise lock`; done when the
      lock holds 0.3.0-beta.3 for linux-arm64, linux-x64 and macos-arm64 with checksums equal to
      the release's `SHA256SUMS` and `mise lock --check --json` reports no problem.
- [ ] 1.2 Rebind the repository runtime to 0.3.0-beta.3 with `ethos hook install` and record the
      rollback digest; done when `ethos status --json` reports 0.3.0-beta.3 with no required gap.
- [ ] 1.3 Record the move under `Unreleased` in `CHANGELOG.md`; done when
      `ethos lane format --check --json` passes.

## 2. Verification

- [ ] 2.1 Check the repository on 0.3.0-beta.3; done when `mise run check` passes and
      `ethos prove --readiness --execute` passes.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
