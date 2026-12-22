## 1. Pin

Evidence files named below are under `build/evidence/rebind-ethos-beta-18/`.

- [x] 1.1 In `.config/mise/config.toml`, move `"github:HengYangDS/ethos"` from `0.2.0-beta.17` to
      `0.2.0-beta.18`. Done when the file declares only that version and `mise config` reads the
      entry. Met 2026-12-22: the file declares `"github:HengYangDS/ethos" = "0.2.0-beta.18"`, and
      `mise config ls` lists the entry for `github:HengYangDS/ethos` (`mise-config.out` under
      `build/evidence/rebind-ethos-beta-18/`).
- [x] 1.2 Regenerate `.config/mise/mise.lock` with native `mise lock`. Done when the lock holds
      0.2.0-beta.18 for linux-arm64, linux-x64 and macos-arm64, each with
      `provenance = "github-attestations"` and the checksum of the release's `SHA256SUMS` and of
      that archive's published digest, and holds no 0.2.0-beta.17 entry, at
      `lockfile_version = 3`; and `mise lock --check --json` reports no problem on any platform.
      Met 2026-12-22: `mise lock` checked three targets and pruned the 0.2.0-beta.17 entry; the
      checksums are `a1ffbb2a…` linux-arm64, `a98b63f0…` linux-x64 and `779eacf6…` on
      macos-arm64, equal to the release's `SHA256SUMS` and the asset digests
      (`release-0.2.0-beta.18.json`, `release-0.2.0-beta.18-SHA256SUMS.txt`);
      `mise lock --check --json` reports no problem on any platform (`mise-lock-check.json`).
- [x] 1.3 Converge the hook runtime to 0.2.0-beta.18 with `ethos hook install` and read it back.
      Done when `ethos status --json` on the lane reports `0.2.0-beta.18` with no required gap.
      Met 2026-12-22: the successor receipt
      `.git/ethos/receipts/runtime-selection/0.2.0-beta.17.json` names selected 0.2.0-beta.18
      (runtime digest `dcb52b87…`, source commit `75c0a7def`), and `ethos status --json` on the
      lane reports `pass` under 0.2.0-beta.18 (`0.2.0b18`) with no required gap
      (`lane-status-after-pin.json`).
- [x] 1.4 Check both generated pipelines with `ethos lane project --check --json` under
      0.2.0-beta.18 and apply the previewed projection only for the drift it reports. Done when
      the check reports both projections conforming, or the applied drift and its check are
      recorded. Met 2026-12-22: the check reports `pass` with state `conforming`, both outputs,
      no edit and no gap (`lane-project-check.json`); `.github/workflows/ci.yml` is not edited.
- [x] 1.5 Read what the paradigm reports on the lane head for the obligations 0.2.0-beta.18 adds
      (`screen-output`, `structured-logging`), and recheck the gate registry's `skills` comment
      against installed 0.2.0-beta.18. Done when each gap, or its absence, is recorded here and
      `system/gates.toml` is edited only if the comment no longer holds. Met 2026-12-22: neither
      `screen-output` nor `structured-logging` reports a gap; the paradigm report
      `ethos lane repair-paradigm --json` gives `report_only: []` and no `required_gaps`
      (`repair-paradigm.json`). The recheck holds: installed 0.2.0-beta.18's packaged `gates.toml`
      still declares `skills` without `required_for_paths`, and the starter `assistant-surfaces`
      rule still requires it under `.agents/skills/**`; the comment stays and `system/gates.toml`
      is not edited. The report also lists 13 pre-existing
      `repository_paradigm_document_relation_departed` gaps under `repaired_gaps`, with state
      planned; this Change does not repair them.

## 2. Record and verify

- [x] 2.1 Point `docs/decisions/README.md`'s link to installed ETHOS's section "Decision records"
      at `v0.2.0-beta.18`. Done when the link names that tag and its anchor exists in the file at
      that tag. Met 2026-12-22: the link names `v0.2.0-beta.18`, and
      `docs/governance/docs-registry.md` at that tag carries `## Decision records`.
- [x] 2.2 Record the move under `Unreleased` in `CHANGELOG.md`, and correct each entry that names
      0.2.0-beta.17 as the locked release. Done when the entry names 0.2.0-beta.18 and no
      Unreleased entry names 0.2.0-beta.17 as the release the repository runs or locks (released
      sections keep their history), and `ethos lane format --check --json` passes. Met
      2026-12-22: `Unreleased` names 0.2.0-beta.18 as the release the repository runs; no
      Unreleased entry names 0.2.0-beta.17 as the locked release; `ethos lane format --apply`
      reformatted the entry's list spacing and `ethos lane format --check --json` passes on
      `7539b80e` (`lane-format-apply.json`, `lane-format-check-2.json`).
- [x] 2.3 Run the `external-links` gate once on the lane's head, as Check in `CONTRIBUTING.md`
      asks of a Change that moves the locked ETHOS release. Done when its result is recorded here.
      Met 2026-12-22 on `7539b80e`: `pass`, one gate, no diagnostics (`external-links.json`).
- [x] 2.4 Review the Change independently, read-only, and answer every finding in code or in
      `design.md`. Done when the findings and their answers are recorded with the reviewer's
      report. Met 2026-12-22: a fresh read-only reviewer of `13d7ba45` reported 1 must-fix, 5
      should-fix and 3 nits (`review-1.md`); all are answered in the commit that carries this
      line.
- [x] 2.5 Run the repository's check under one host ticket. Done when `mise run check` passes on
      the commit it names. Met 2026-12-22: host ticket
      `01797952341402148000-73198-4809f68c776fc061.json` (queued 23:12:22, admitted 23:13:26,
      released 23:13:38 exit 0) ran `mise run check` on `c35b2f79`: `ethos lane format --check`
      passed, `ethos lane project --check` conforming, `ethos prove --host --execute` observed
      with 9 gates and no gaps (`check-ticket.out`, `check-ticket.log`).

Workflow follow-up, not tasks: the archive of this source-only Change, one full proof of the
archive head (`ethos prove --execute --full --change rebind-ethos-beta-18`), landing on `dev`,
publication to each Forge, and the Lane's retirement. The next Change re-anchors the authorizing
rebuild record `remove-generated-line-from-history` on the new `dev` head, so the record binds
again.
