## 1. Pin

- [x] 1.1 In `.config/mise/config.toml`, move `"github:HengYangDS/ethos"` from `0.2.0-beta.16` to
      `0.2.0-beta.17`. Done when the file declares only that version and `mise config` reads the
      entry. Met 2026-12-21: the file declares `"github:HengYangDS/ethos" = "0.2.0-beta.17"` and
      `mise config` lists the entry for `github:HengYangDS/ethos` (`mise-config.out` under
      `build/evidence/rebind-ethos-beta-17/`; `mise-lock.out` holds the declaration `mise lock`
      read).
- [x] 1.2 Regenerate `.config/mise/mise.lock` with native `mise lock`. Done when the lock holds
      0.2.0-beta.17 for linux-arm64, linux-x64 and macos-arm64, each with
      `provenance = "github-attestations"` and the checksum of the release's `SHA256SUMS` and of
      that archive's published digest, and holds no 0.2.0-beta.16 entry, at
      `lockfile_version = 3`; and `mise lock --check --json` reports no problem on any platform.
      Met 2026-12-21: `mise lock` checked three targets and pruned the 0.2.0-beta.16 entry; the
      checksums are `227f29a2…` linux-arm64, `7e197216…` linux-x64 and `5ecf3c1e…` macos-arm64,
      equal to the release's `SHA256SUMS` and asset digests (`release-0.2.0-beta.17.json`,
      `release-0.2.0-beta.17-SHA256SUMS.txt`); `mise lock --check --json` reports no problem on any
      platform (`mise-lock-check.json`).
- [x] 1.3 Read back the runtime selection and the lane's status. Done when the selection receipt
      names 0.2.0-beta.17 as current with its rollback, and `ethos status --json` on the lane
      reports ready under 0.2.0b17. Met 2026-12-21: the successor receipt
      `.git/ethos/receipts/runtime-selection/0.2.0-beta.16.json` names selected 0.2.0-beta.17
      (runtime digest `4766c8b3…`); the installed hook reports `d035d856…` (0.2.0-beta.16) as its
      rollback (`data.hook_runtime.rollback.runtime` in `lane-status-after-pin.json`), and
      `ethos status --json` reports `pass` under 0.2.0-beta.17 (`0.2.0b17`, source commit
      `695fb13d…`) with no required gap (`lane-status-after-pin.json`).
- [x] 1.4 Check both generated pipelines with `ethos lane project --check --json` under
      0.2.0-beta.17 and apply the previewed projection only for the drift it reports. Done when the
      check reports both projections conforming, or the applied drift and its check are recorded.
      Met 2026-12-21: the check reported `generated_projection_drift:.github/workflows/ci.yml`
      (`lane-project-check.json`); the preview changed the upload step's `if:` to
      `${{ !cancelled() && hashFiles('build/evidence/ci/verification.json') != '' }}`
      (`lane-project-preview.json`, `lane-project-preview.patch`), applied after prewrite with
      `--expect-head ddb26fae…` (`lane-project-apply.json`); the second check reports `pass` with no
      gap (`lane-project-check2.json`).
- [x] 1.5 Read what the paradigm reports on the lane head for the obligations 0.2.0-beta.17 adds,
      `document-metadata-keys`, `decision-record-form` and `positive-contract`, and `release-age`;
      recheck the gate registry's `skills` comment against installed 0.2.0-beta.17. Done when each
      gap, or its absence, is recorded here and the recheck is recorded; `system/gates.toml` is
      edited only if the comment no longer holds. Met 2026-12-21: the paradigm report
      `ethos lane repair-paradigm --json` gives `report_only: []`, no `required_gaps` and
      `ethos_release_age_seconds: 0` (`repair-paradigm.json`), so none of
      `document-metadata-keys`, `decision-record-form`, `positive-contract` or `release-age`
      reports a gap on the head. The recheck holds: installed
      0.2.0-beta.17's packaged `gates.toml` still declares `skills` without `required_for_paths`,
      and the starter `assistant-surfaces` rule still requires it under `.agents/skills/**`; the
      comment stays and `system/gates.toml` is not edited. The report also lists 13 pre-existing
      `repository_paradigm_document_relation_departed` gaps (`docs/README.md`, `docs/charter.md`
      and others) under `repaired_gaps`, with `state: planned` and next action
      `ethos lane repair-paradigm --apply --json`; this Change does not repair them.

## 2. Record and verify

- [x] 2.1 Point `docs/decisions/README.md`'s link to installed ETHOS's section "Decision records"
      at `v0.2.0-beta.17`. Done when the link names that tag and its anchor exists in the file at
      that tag. Met 2026-12-21: the link names `v0.2.0-beta.17`, and
      `docs/governance/docs-registry.md` at that tag carries `## Decision records` (read through the
      GitHub contents API).
- [x] 2.2 Record the move under `Unreleased` in `CHANGELOG.md`, and correct each entry that names
      0.2.0-beta.16 as the locked release. Done when the entry names 0.2.0-beta.17 and no
      Unreleased entry names 0.2.0-beta.16 as the release the repository runs or locks (released
      sections keep their history), and `ethos lane format --check --json` passes. Met 2026-12-21:
      `Unreleased` names 0.2.0-beta.17 as the release the repository runs and the lock holds; no
      Unreleased entry names 0.2.0-beta.16 as the locked release; the lane format check
      `ethos lane format --check --json` passes (`lane-format-check7.json`, and task 2.5's check on
      the final head).
- [x] 2.3 Run the `external-links` gate once on the lane's head, as Check in `CONTRIBUTING.md`
      asks of a Change that moves the locked ETHOS release. Done when its result is recorded here.
      Met on `cc93c777` at 00:56: `pass`, one gate, no diagnostics (`external-links-cc93c777.json`).
- [x] 2.4 Review the Change independently, read-only, and answer every finding in code or in
      `design.md`. Done when the findings and their answers are recorded with the reviewer's
      report. Met 2026-12-21: a fresh read-only reviewer of `4239f250` reported 2 must-fix, 3
      should-fix and 5 nits (`review-1.md`); 9 are answered in the commit that carries this
      line, and the byte-width finding is answered as refuted there.
- [x] 2.5 Run the repository's check under one host ticket. Done when `mise run check` passes on
      the commit it names. Met 2026-12-21: host ticket `70140` (queued 02:38:59, admitted 02:48:15,
      released 02:48:31 exit 0) ran `mise run check` on `1dde0f0`: `ethos lane format --check`
      passed, `ethos lane project --check` conforming, `ethos prove --host --execute` observed with
      9 gates and no gaps (`check-ticket2.out`). The first ticket `30342` stopped at the prose gate
      on two words, fixed in `1dde0f0`.

Workflow follow-up, not tasks: the archive, one full proof of the archive head (`ethos prove
--execute --full`), landing on `dev`, publication to each Forge (GitLab once a runner is online),
the next release, and the retirement of the Lane.
