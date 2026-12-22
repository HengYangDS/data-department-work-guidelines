## 1. Pin

- [ ] 1.1 In `.config/mise/config.toml`, move `"github:HengYangDS/ethos"` from `0.2.0-beta.17` to
      `0.2.0-beta.18`. Done when the file declares only that version and `mise config` reads the
      entry.
- [ ] 1.2 Regenerate `.config/mise/mise.lock` with native `mise lock`. Done when the lock holds
      0.2.0-beta.18 for linux-arm64, linux-x64 and macos-arm64, each with
      `provenance = "github-attestations"` and the checksum of the release's `SHA256SUMS` and of
      that archive's published digest, and holds no 0.2.0-beta.17 entry, at
      `lockfile_version = 3`; and `mise lock --check --json` reports no problem on any platform.
- [ ] 1.3 Converge the hook runtime to 0.2.0-beta.18 with `ethos hook install` and read it back.
      Done when `ethos status --json` on the lane reports `0.2.0-beta.18` with no required gap.
- [ ] 1.4 Check both generated pipelines with `ethos lane project --check --json` under
      0.2.0-beta.18 and apply the previewed projection only for the drift it reports. Done when
      the check reports both projections conforming, or the applied drift and its check are
      recorded.
- [ ] 1.5 Read what the paradigm reports on the lane head for the obligations 0.2.0-beta.18 adds
      (`screen-output`, `structured-logging`), and recheck the gate registry's `skills` comment
      against installed 0.2.0-beta.18. Done when each gap, or its absence, is recorded here and
      `system/gates.toml` is edited only if the comment no longer holds.

## 2. Record and verify

- [ ] 2.1 Point `docs/decisions/README.md`'s link to installed ETHOS's section "Decision records"
      at `v0.2.0-beta.18`. Done when the link names that tag and its anchor exists in the file at
      that tag.
- [ ] 2.2 Record the move under `Unreleased` in `CHANGELOG.md`, and correct each entry that names
      0.2.0-beta.17 as the locked release. Done when the entry names 0.2.0-beta.18 and no
      Unreleased entry names 0.2.0-beta.17 as the release the repository runs or locks (released
      sections keep their history), and `ethos lane format --check --json` passes.
- [ ] 2.3 Run the `external-links` gate once on the lane's head, as Check in `CONTRIBUTING.md`
      asks of a Change that moves the locked ETHOS release. Done when its result is recorded here.
- [ ] 2.4 Review the Change independently, read-only, and answer every finding in code or in
      `design.md`. Done when the findings and their answers are recorded with the reviewer's
      report.
- [ ] 2.5 Run the repository's check under one host ticket. Done when `mise run check` passes on
      the commit it names.

## 3. Workflow follow-up (not tasks)

- Archive the Change (it is source-only), one full proof of the archive head
  (`ethos prove --execute --full --change rebind-ethos-beta-18`), landing on `dev`, publication to
  each Forge, and the Lane's retirement.
- The next Change re-anchors the authorizing rebuild record `remove-generated-line-from-history`
  on the new `dev` head, so the record binds again.
