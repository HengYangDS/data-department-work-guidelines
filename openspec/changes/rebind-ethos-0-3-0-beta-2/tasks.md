## 1. Pin

- [x] 1.1 Move `"github:HengYangDS/ethos"` in `.config/mise/config.toml` from 0.3.0-beta.1 to
      0.3.0-beta.2 and regenerate `.config/mise/mise.lock` with native `mise lock`; done when the
      lock holds 0.3.0-beta.2 for linux-arm64, linux-x64 and macos-arm64 with checksums equal to
      the release's `SHA256SUMS` and `mise lock --check --json` reports no problem. (2026-12-27:
      `mise lock` wrote `lockfile_version = 3` and pruned the 0.3.0-beta.1 entry; the three
      checksums are `081a60a6…`, `a17c0d84…` and `a0915db4…`, equal to the release's
      `SHA256SUMS`; `mise lock --check --json` reports no problem on 3 targets; `mise install
      --locked` installed 0.3.0-beta.2.)
- [x] 1.2 Rebind the repository runtime to 0.3.0-beta.2 with `ethos hook install` and record the
      rollback digest; done when `ethos status --json` reports 0.3.0-beta.2 with no required gap.
      (2026-12-27: `ethos hook install --runtime <0.3.0-beta.2 runtime> --reason …` selected
      digest `674f379f…` (source commit `86314cde`) and wrote the successor receipt
      `.git/ethos/receipts/runtime-selection/0.3.0-beta.1.json`; `ethos status --change
      rebind-ethos-0-3-0-beta-2 --json` reports 0.3.0-beta.2 with no required gap.)
- [x] 1.3 Record the move under `Unreleased` in `CHANGELOG.md`; done when
      `ethos lane format --check --json` passes. (2026-12-27: `Unreleased` has a `Changed` entry
      for the pin.)

## 2. Verification

- [x] 2.1 Check the repository on 0.3.0-beta.2; done when `mise run check` passes and
      `ethos prove --readiness --execute` passes. (2026-12-27 on commit `afa56220`: `mise run
      check` passed: lane format 56 files with 0 changed, lane project conforming and `ethos prove
      --host --execute` pass; readiness passed with no gap.)

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
