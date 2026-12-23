## 1. Pin

Evidence files named below are under `build/evidence/rebind-ethos-0-2-0/`.

- [x] 1.1 In `.config/mise/config.toml`, move `"github:HengYangDS/ethos"` from `0.2.0-beta.18` to
      `0.2.0`. Done when the file declares only that version and `mise config` reads the entry.
      Met 2026-12-23: the file declares `"github:HengYangDS/ethos" = "0.2.0"`, and
      `mise config ls` lists the entry for `github:HengYangDS/ethos` (`mise-config.out` under
      `build/evidence/rebind-ethos-0-2-0/`).
- [x] 1.2 Regenerate `.config/mise/mise.lock` with native `mise lock`. Done when the lock holds
      0.2.0 for linux-arm64, linux-x64 and macos-arm64, each with
      `provenance = "github-attestations"` and the checksum of the release's `SHA256SUMS` and of
      that archive's published digest, and holds no 0.2.0-beta.18 entry, at
      `lockfile_version = 3`; and `mise lock --check --json` reports no problem on any platform.
      Met 2026-12-23: `mise lock` checked three targets and pruned the 0.2.0-beta.18 entry; the
      checksums are `0f88683a…` on linux-arm64, `561012de…` on linux-x64 and `c1f2e4bb…` on
      macos-arm64, equal to the release's `SHA256SUMS` and the asset digests
      (`release-0.2.0.json`, `release-0.2.0-SHA256SUMS.txt`); `mise lock --check --json` reports
      no problem on any platform (`mise-lock-check.json`). `mise install --locked` installed
      0.2.0 (runtime digest `2e61104b…`; `hook-install-3.json`).
- [x] 1.3 Converge the hook runtime to 0.2.0 with `ethos hook install` and read it back. Done
      when `ethos status --json` on the lane reports `0.2.0` with no required gap. Met
      2026-12-23: with the pin committed at `40b29d9e`, `ethos hook install` with `--runtime` and
      `--reason` wrote the successor receipt
      `.git/ethos/receipts/runtime-selection/0.2.0-beta.18.json`, naming selected 0.2.0 (runtime
      digest `2e61104b…`, source commit `4521849e`); `ethos status --json` on the lane reports
      `pass` under 0.2.0 with no required gap (`hook-install-3.json`,
      `lane-status-after-pin.json`). A run without `--runtime` keeps the accepted branch's pin
      (0.2.0-beta.18) until the Change lands.
- [x] 1.4 Check both generated pipelines with `ethos lane project --check --json` under 0.2.0
      and apply the previewed projection only for the drift it reports. Done when the check
      reports both projections conforming, or the applied drift and its check are recorded. Met
      2026-12-23: the check reports `pass` with state `conforming`, both outputs, no edit and no
      gap (`lane-project-check.json`); `.github/workflows/ci.yml` is not edited.
- [x] 1.5 Read what the paradigm reports on the lane head under 0.2.0 and recheck the gate
      registry's `skills` comment against installed 0.2.0. Done when each gap, or its absence,
      is recorded here and `system/gates.toml` is edited only if the comment no longer holds. Met
      2026-12-23: `ethos lane repair-paradigm --json` gives `report_only: []` and no required gap
      (`repair-paradigm.json`). The recheck holds: installed 0.2.0's packaged `gates.toml`
      declares `skills` without `required_for_paths`, and its `surfaces.toml` names the `skills`
      surface with carrier `.agents/skills`; the comment stays and `system/gates.toml` is not
      edited. The report also lists 13 pre-existing
      `repository_paradigm_document_relation_departed` gaps with state planned; this Change does
      not repair them.

## 2. Record and verify

- [x] 2.1 Point `docs/decisions/README.md`'s link to installed ETHOS's section "Decision records"
      at `v0.2.0`. Done when the link names that tag and its anchor exists in the file at that
      tag. Met 2026-12-23: the link names `v0.2.0`, and `docs/governance/docs-registry.md` at that
      tag carries `## Decision records`.
- [x] 2.2 Record the move under `Unreleased` in `CHANGELOG.md`, and correct each entry that names
      0.2.0-beta.18 as the locked release. Done when the entry names 0.2.0 and no Unreleased
      entry names 0.2.0-beta.18 as the release the repository runs or locks (released sections
      keep their history), and `ethos lane format --check --json` passes. Met 2026-12-23:
      `Unreleased` names 0.2.0 as the release the repository runs; no Unreleased entry names
      0.2.0-beta.18 as the locked release; `ethos lane format --check --json` passes
      (`lane-format-check-2.json`).
- [x] 2.3 Run the `external-links` gate once on the lane's head, as Check in `CONTRIBUTING.md`
      asks of a Change that moves the locked ETHOS release. Done when its result is recorded
      here. Met 2026-12-23 on `d53da819`: `pass`, one gate, no diagnostic
      (`external-links.json`).
- [x] 2.4 Review the Change independently, read-only, and answer every finding in code or in
      `design.md`. Done when the findings and their answers are recorded with the reviewer's
      report. Met 2026-12-23: a fresh read-only reviewer of `3f724a31` reported 1 must-fix, 2
      should-fix and 2 nits (`review-1.md`); all are answered in the commit that carries this
      line.
- [x] 2.5 Run the repository's check under one host ticket. Done when `mise run check` passes on
      the commit it names. Met 2026-12-23: host ticket
      `01798005703284508000-67420-de070822135890c0.json` (queued 14:01:44, admitted 14:06:03,
      released 14:06:17 exit 0) ran `mise run check` on `05c4dddb`: `ethos lane format --check`
      passed, `ethos lane project --check` passed, `ethos prove --host --execute` observed with
      no gap (`check-ticket.out`, `check-ticket.log`).

Workflow follow-up, not tasks: the archive of this source-only Change, one full proof of the
archive head (`ethos prove --execute --full --change rebind-ethos-0-2-0`), landing on `dev`,
publication to each Forge, and the Lane's retirement. The next Change re-anchors the authorizing
rebuild record `remove-generated-line-from-history` on the new `dev` head, so the record binds
again.
