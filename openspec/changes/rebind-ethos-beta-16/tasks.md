## 1. Pin

- [x] 1.1 In `.config/mise/config.toml`, move `"github:HengYangDS/ethos"` from `0.2.0-beta.15` to
      `0.2.0-beta.16`. Done when the file declares only that version and `mise config` reads the
      entry. Met 2026-12-17: the file declares `"github:HengYangDS/ethos" = "0.2.0-beta.16"` and
      `mise config` lists the entry for `github:HengYangDS/ethos`.
- [x] 1.2 Regenerate `.config/mise/mise.lock` with native `mise lock`. Done when the lock holds
      0.2.0-beta.16 for linux-arm64, linux-x64 and macos-arm64, each with
      `provenance = "github-attestations"` and the checksum of the release's `SHA256SUMS` and of
      that archive's published digest, and holds no 0.2.0-beta.15 entry, at
      `lockfile_version = 3`. Met 2026-12-17: `mise lock` 2026.12.9 checked three targets and
      pruned the 0.2.0-beta.15 entry; the checksums are `0f075daf…` linux-arm64, `8bd512f5…`
      linux-x64 and `a38b2cd6…` macos-arm64, equal to the release's `SHA256SUMS` and asset
      digests (`build/evidence/rebind-ethos-beta-16/release-0.2.0-beta.16.json`,
      `release-0.2.0-beta.16-SHA256SUMS.txt`); `mise lock --check --json` reports no problem on
      any platform (`mise-lock-check.json`).
- [x] 1.3 Read back the runtime selection on the lane and the lane's status under it. Done when
      `CURRENT` names the 0.2.0-beta.16 runtime, `ROLLBACK` names the 0.2.0-beta.15 runtime, and
      `ethos status --json` reports the lane ready under 0.2.0-beta.16. Met 2026-12-17:
      `hook install` at 12:18 selected `d035d856…` (0.2.0-beta.16) with `fda39382…`
      (0.2.0-beta.15) as rollback (`.git/ethos/receipts/runtime-selection/0.2.0-beta.15.json`);
      `ethos status --json` reports `ready` on `26426dae` under 0.2.0b16.
- [x] 1.4 Check both generated pipelines with `ethos lane project --check --json` under
      0.2.0-beta.16 and apply the previewed projection only for the drift it reports. Done when
      the check reports both projections conforming. Met 2026-12-17: `conforming` for both
      outputs (`output_count` 2), so nothing was applied
      (`build/evidence/rebind-ethos-beta-16/lane-project-check.json`).
- [x] 1.5 Read what the paradigm reports on the lane head for the obligations 0.2.0-beta.16 adds,
      `pipeline-proof` and `release-age`. Done when each gap, or its absence, is recorded here.
      Met 2026-12-17: `ethos status --json` reports no required gap, and
      `ethos lane repair-paradigm --json` reports `report_only: []` and
      `ethos_release_age_seconds: 0`; neither `pipeline-proof` nor `release-age` reports a gap
      (`build/evidence/rebind-ethos-beta-16/repair-paradigm.json`). The ten reported
      `repository_paradigm_document_relation_departed` gaps predate 0.2.0-beta.16
      (`build/evidence/trim-gitignore-editor-state-entries/status3.json`, 2026-12-15 14:29:51,
      runtime 0.2.0-beta.15).

## 2. Record and verify

- [x] 2.1 Point `docs/decisions/README.md`'s link to installed ETHOS's section "Decision records"
      at `v0.2.0-beta.16`. Done when the link names that tag and its anchor exists in the file at
      that tag. Met 2026-12-17: the link names `v0.2.0-beta.16`, and
      `docs/governance/docs-registry.md` at that tag carries `## Decision records`.
- [x] 2.2 Record the move under `Unreleased` in `CHANGELOG.md`, and correct each entry that
      names 0.2.0-beta.15 as the locked release. Done when the entry names 0.2.0-beta.16 and no
      Unreleased entry names 0.2.0-beta.15 as the release the repository runs or locks. Met
      2026-12-17: `Unreleased` names 0.2.0-beta.16 as the release the repository runs and as the
      tag the lock holds; `ethos lane format --check --json` passes.
- [x] 2.3 Run the `external-links` gate once on the lane's head, as Check in `CONTRIBUTING.md`
      asks of a Change that moves the locked ETHOS release. Done when its result is recorded
      here. Met on `26426dae` at 12:55:40: pass, one gate, no diagnostics
      (`build/evidence/rebind-ethos-beta-16/external-links-26426dae.json`); a second pass on
      `ac57bbc4` at 13:22:47 also passed (`external-links-ac57bbc4.json`).
- [x] 2.4 Review the Change independently, read-only, and answer every finding in code or in
      `design.md`. Done when the findings and their answers are recorded with the reviewer's
      report. Met 2026-12-17: a fresh read-only reviewer of `ac57bbc4` found 3 must-fix, 5
      should-fix and 6 nits; each is answered in the commit after it
      (`build/evidence/rebind-ethos-beta-16/review-1.md`).
- [x] 2.5 Run the repository's check under one host ticket. Done when `mise run check` passes on
      the commit it names. Met on `d331f62c`: exit 0, format `passed`, project `conforming`,
      host proof `observed`; ticket `01797487391779821000-8057-c103ffb530d91021.json`, admitted
      14:04:11, released 14:04:29 (`build/evidence/rebind-ethos-beta-16/host-ticket-lines.md`).

Workflow follow-up, not tasks: the archive, one full proof of the archive head (`ethos prove
--execute --full`), landing on `dev`, publication to each Forge, edition 11.1.0, and the Lane's
retirement.
