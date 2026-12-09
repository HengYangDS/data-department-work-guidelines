Every command named here is light, except the repository's check and the full proof: each of those
runs as the child of one host ticket. No task changes a guideline, specification, Skill, gate or
declared command.

## 1. Runtime

- [x] 1.1 Replace the 0.2.0-beta.13 declaration in `.config/mise/config.toml` with the rows of
      `ethos-0.2.0-beta.14.mise.toml`, keeping the linux-arm64, linux-x64 and macos-arm64
      platforms, and lock it again with native `mise lock`. Done when each row equals the published
      row, each checksum equals `SHA256SUMS` and that archive's published digest, the lock holds
      0.2.0-beta.14 for those three platforms and no 0.2.0-beta.13 entry, names only ETHOS and
      keeps `lockfile_version = 3`. Met 2026-12-09 14:16: the rows compared equal, the checksums
      against `SHA256SUMS` and the asset digests at 14:07.
- [ ] 1.2 Install the locked supply with byte-code writing off, compare the installed runtime's
      files with its manifest's inventory, and bind the repository family to the 0.2.0-beta.14
      runtime with the locked console's `hook install`, keeping 0.2.0-beta.13 as the rollback. Done
      when the selection names 0.2.0-beta.14 as current and 0.2.0-beta.13 as rollback, and
      `ethos status --json` reports the lane ready under the 0.2.0-beta.14 runtime.
- [x] 1.3 Check both pipelines with `ethos lane project --check --json` under the 0.2.0-beta.14
      runtime, applying the previewed projection only for the drift it reports. Done when the check
      reports both projections conforming. Met 2026-12-09 14:18:28 under 0.2.0b14: `conforming`,
      no drift, so nothing was applied.
- [ ] 1.4 Read what the `changelog-preamble` and `agents-entry` obligations report on the lane head
      under the 0.2.0-beta.14 runtime. Done when each gap, or its absence, is recorded here.

## 2. Record and verify

- [x] 2.1 Change the `Unreleased` Changelog entry that names the ETHOS release the repository runs
      so that it names 0.2.0-beta.14. Done when the entry names no other release as the one the
      repository runs and `ethos lane format --check --json` passes. Met 2026-12-09 14:19:46.
- [ ] 2.2 Run the `external-links` gate once on the lane's head. Done when its result is recorded
      here.
- [ ] 2.3 Run the repository's check on the lane head. Done when `mise run check` passes.
- [ ] 2.4 Run the full proof on the lane head. Done when it reports `proven`.
