Every command named here is light, except the repository's check: it runs as the child of one host
ticket. No task changes a guideline, specification or gate.

## 1. Pin

- [x] 1.1 In `.config/mise/config.toml`, replace the `[tools."http:ethos"]` table and its
      `.platforms` sub-table with `"github:HengYangDS/ethos" = "0.2.0-beta.15"` under `[tools]`,
      add `locked_verify_provenance = true` to `[settings]`, and correct the comment above the
      entry. Done when the file declares ETHOS only through that entry and `mise config` reads it.
      Met 2026-12-16: `mise config` lists the lane's file with `github:HengYangDS/ethos` as its
      one tool.
- [x] 1.2 Regenerate `.config/mise/mise.lock` with native `mise lock`. Done when the lock holds
      0.2.0-beta.15 under `github:HengYangDS/ethos` for linux-arm64, linux-x64 and macos-arm64,
      each with `provenance = "github-attestations"` and the checksum the replaced `http:ethos`
      entry held, and no `http:ethos` entry. Met 2026-12-16: `mise lock` 2026.12.9 checked three
      targets and pruned the `http:ethos` entry; the checksums are `a3d4ab95…`, `265bceef…` and
      `e6a50000…`, as before, and the file keeps `lockfile_version = 3`.
- [x] 1.3 Install the locked supply with provenance verification forced, and read the runtime back.
      Done when `mise install --locked --force` verifies the release's GitHub artifact attestation
      and `mise exec --locked -- ethos --version` reports 0.2.0-beta.15. Met 2026-12-16 on macOS:
      the install printed "GitHub artifact attestations verified", and the runtime reports
      `ethos 0.2.0-beta.15 (0.2.0b15; 9eab17bf2367; OpenSpec 2.3.0)`. The Linux entries were
      written by `mise lock`; no run here installs them, so their attestation check is unproved.
- [x] 1.4 Record the move under `Unreleased` in `CHANGELOG.md`. Done when the entry names the pin,
      the setting and the unchanged version, and no earlier entry names `http:ethos` as the
      current form. Met 2026-12-16: the entry under `Changed` in `Unreleased`, placed before the
      entry that names 0.2.0-beta.15, names all three; no other entry names `http:ethos`.

## 2. Verify

- [x] 2.1 Review the Change independently, read-only, and answer every finding in code or in
      `design.md`. Done when the findings and their answers are recorded with the reviewer's
      report. Met 2026-12-16: a fresh read-only reviewer of `08e580ac` found 1 must-fix, 10
      should-fix and 7 nits; each is answered in the commit after it
      (`build/evidence/ethos-github-pin/review-1.md`).
- [x] 2.2 Run the repository's check under one host ticket. Done when `mise run check` passes on the
      commit it names. Met on `c79e4471`, 19:39:44 to 19:39:58, exit 0, every verdict `pass`, under
      the ticket `01797421079303030000-64664-8e9b1765ee7a2805`
      (`build/evidence/ethos-github-pin/host-ticket-lines.md`).

Workflow follow-up, not tasks: the archive, one full proof of the archive head, landing on `dev`,
publication to each Forge once commit `aa62305a` is repaired, and the Lane's retirement.
