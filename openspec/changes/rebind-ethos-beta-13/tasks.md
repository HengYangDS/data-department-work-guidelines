## 1. Runtime

- [x] 1.1 Replace the 0.2.0-beta.12 declaration in `.config/mise/config.toml` with the one published
      with 0.2.0-beta.13, keeping the linux-arm64, linux-x64 and macos-arm64 platforms, checked
      against the release's `SHA256SUMS` and asset digests, and lock it again with native `mise
      lock`; done when the lock holds 0.2.0-beta.13 for those three platforms, no 0.2.0-beta.12
      entry remains, the lock names only ETHOS and it keeps `lockfile_version = 3`.
- [x] 1.2 Bind the repository family to the 0.2.0-beta.13 runtime with the locked console's `hook
      install`, keeping 0.2.0-beta.12 as the rollback; done when `ethos status` reports the lane
      ready under the 0.2.0-beta.13 runtime.
- [x] 1.3 Check both pipelines with `ethos lane project --check --json` under the 0.2.0-beta.13
      runtime, applying the previewed projection only for the drift it reports; done when the check
      reports both projections conforming.
- [x] 1.4 Record the move under Changed in the Changelog; done when the repository check passes.

## 2. Verification

- [x] 2.1 Run the `external-links` gate once on the lane's head; done when its result is recorded
      here. Result on `fe685aa1`: pass, one gate, no diagnostics, 2026-12-05 21:28:44 to 21:28:50
      (`ethos prove --host --execute --gate external-links --expect-head …`).
