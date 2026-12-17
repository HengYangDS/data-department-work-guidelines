## 1. Pin

- [ ] 1.1 In `.config/mise/config.toml`, move `"github:HengYangDS/ethos"` from `0.2.0-beta.15` to
      `0.2.0-beta.16`. Done when the file declares only that version and `mise config` reads the
      entry.
- [ ] 1.2 Regenerate `.config/mise/mise.lock` with native `mise lock`. Done when the lock holds
      0.2.0-beta.16 for linux-arm64, linux-x64 and macos-arm64, each with
      `provenance = "github-attestations"` and the checksum of the release's `SHA256SUMS` and of
      that archive's published digest, and holds no 0.2.0-beta.15 entry, at
      `lockfile_version = 3`.
- [ ] 1.3 Read back the runtime selection on the lane and the lane's status under it. Done when
      `CURRENT` names the 0.2.0-beta.16 runtime, `ROLLBACK` names the 0.2.0-beta.15 runtime, and
      `ethos status --json` reports the lane ready under 0.2.0-beta.16.
- [ ] 1.4 Check both generated pipelines with `ethos lane project --check --json` under
      0.2.0-beta.16 and apply the previewed projection only for the drift it reports. Done when
      the check reports both projections conforming.
- [ ] 1.5 Read what the paradigm reports on the lane head for the obligations 0.2.0-beta.16 adds,
      `pipeline-proof` and `release-age`. Done when each gap, or its absence, is recorded here.

## 2. Record and verify

- [ ] 2.1 Point `docs/decisions/README.md`'s link to installed ETHOS's section "Decision records"
      at `v0.2.0-beta.16`. Done when the link names that tag and its anchor exists in the file at
      that tag.
- [ ] 2.2 Record the move under `Unreleased` in `CHANGELOG.md`, and correct each entry that names
      0.2.0-beta.15 as the release the repository runs. Done when the entry names
      0.2.0-beta.16 and no Unreleased entry names another release as the one the repository runs.
- [ ] 2.3 Run the `external-links` gate once on the lane's head, as Check in `CONTRIBUTING.md`
      asks of a Change that moves the locked ETHOS release. Done when its result is recorded
      here.
- [ ] 2.4 Review the Change independently, read-only, and answer every finding in code or in
      `design.md`. Done when the findings and their answers are recorded with the reviewer's
      report.
- [ ] 2.5 Run the repository's check under one host ticket. Done when `mise run check` passes on
      the commit it names.
