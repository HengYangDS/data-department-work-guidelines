Every command named here is light, except the repository's check: it runs as the child of one host
ticket. No task changes a guideline, specification or gate.

## 1. Runtime

- [x] 1.1 Replace the 0.2.0-beta.14 declaration in `.config/mise/config.toml` with the rows of
      `ethos-0.2.0-beta.15.mise.toml`, keeping linux-arm64, linux-x64 and macos-arm64, and lock it
      again with native `mise lock`. Done when each row equals the published row, each checksum equals
      `SHA256SUMS` and that archive's published digest, and the lock holds 0.2.0-beta.15 for those
      three platforms with no 0.2.0-beta.14 entry. Met 2026-12-13 11:10: the three rows were copied
      from `ethos-0.2.0-beta.15.mise.toml` (807 bytes, sha256 `c9362d4d…`), and their checksums are
      that file's archive lines checked against `SHA256SUMS` in the same batch (`a3d4ab95…`
      linux-arm64, `265bceef…` linux-x64, `e6a50000…` macos-arm64); `mise lock` 2026.12.6 wrote the
      lock at 11:10:43 with beta.15 for the three platforms and `lockfile_version = 3`, and pruned
      the beta.14 entry.
- [x] 1.2 Install the locked supply with byte-code writing off, compare the installed runtime's files
      with its manifest, and bind the family to the 0.2.0-beta.15 runtime with `hook install`, keeping
      0.2.0-beta.14 as the rollback. Done when the selection names 0.2.0-beta.15 as current and
      0.2.0-beta.14 as rollback, and `ethos status --json` reads ready under the new runtime. Met
      2026-12-13: `mise install --locked` ran with `PYTHONDONTWRITEBYTECODE=1`, and the archive's own
      launcher runs the interpreter with `-B`; ETHOS's `runtime_file_inventory` over the installed
      runtime equals the manifest's 13,797 entries, none missing, extra or differing. `hook install`
      at 11:16:02 selected runtime `fda39382…` (0.2.0-beta.15); `.git/ethos/runtime/CURRENT` names it
      and `ROLLBACK` names `c9abff8d…` (0.2.0-beta.14), read at 11:16; `ethos status --json` on the
      lane at 11:17:05 reports `pass` under 0.2.0b15.
- [x] 1.3 Check both generated pipelines with `ethos lane project --check --json` and apply the
      preview only for the drift it reports. Done when the check reports both projections conforming.
      Met 2026-12-13 11:17:22 under 0.2.0b15: `conforming`, no drift, so nothing was applied.

## 2. Licence and the affected step

- [x] 2.1 Declare `license = "CC-BY-4.0"` under `[release]` in `.ethos/release.toml`, and read the
      paradigm's report for the licence obligation on the lane head. Done when the report shows no gap
      for the declaration. Met 2026-12-13: the key was added at 11:18:53, and
      `repository_paradigm_report` over `git ls-tree` at head `47ae10a8` reports no `license-grant`,
      `license-entry`, `license-declaration` or `license-metadata` gap; its one required gap is the
      `line-ending` on `.gitattributes` that the call without Git's attribute readings produces, as
      the beta.14 bind's evidence records.
- [x] 2.2 Replace `LICENSE` with the CC BY 4.0 legal code fetched from
      `https://creativecommons.org/licenses/by/4.0/legalcode.txt` (18,657 bytes, sha256 `9ba9550a…`),
      and change `README.md`'s licence line to name CC BY 4.0 and link it. Done when the file holds
      that text and the README line names the licence and links the grant. Met 2026-12-13: the file
      holds the fetched text, and the native formatter made the repository's layout, collapsing its
      ten doubled blank lines into one and keeping one final newline (18,647 bytes), with no word
      changed; the README line reads `[CC BY 4.0 License](LICENSE).`
- [x] 2.3 Set `license: CC-BY-4.0` in `.agents/skills/data-department-work/SKILL.md` and copy the
      `digest` the `skills` gate reports into `package.toml`'s `expected_digest`. Done when the gate
      passes with the new digest. Met 2026-12-13: the gate reported `sha256:93a8c085…` for the edited
      `SKILL.md`, `package.toml` takes it, and the gate passes at 11:22:46.
- [x] 2.4 In `CONTRIBUTING.md` step 3 of "Publish a release", drop `--tag vX.Y.Z` and say the tag name
      derives from the committed `VERSION`. Done when the step names no `--tag` and the command it
      gives is the one 0.2.0-beta.15 accepts (`ethos land --release --help` at the installed release).
      Met 2026-12-13 11:21: the step runs
      `ethos land --release --expect-head OID --release-head OID --json` and says the name derives
      from the committed `VERSION`; `ethos land --release --help` under 0.2.0b15 offers no `--tag`.
- [x] 2.5 Record the move and the licence under `Unreleased` in `CHANGELOG.md`, and correct the entry
      that names the release this repository runs. Done when the entry names 0.2.0-beta.15 and the
      licence change, and names no other release as the one the repository runs. Met 2026-12-13
      11:22: `Unreleased` gains `Changed`, whose first entry names 0.2.0-beta.15 as the release the
      repository runs and whose second names CC BY 4.0, and `Fixed`, whose last entry records step
      3's dropped `--tag`.

## 3. Verify

- [x] 3.1 Run the `external-links` gate once on the lane's head, as Check in `CONTRIBUTING.md` asks of
      a Change that moves the locked release. Done when its result is recorded here. Met on
      `47ae10a8`: pass, no diagnostics, 2026-12-13 11:32:30 to 11:32:35.
- [x] 3.2 Run the repository's check under one host ticket. Done when `mise run check` passes on the
      commit it names. Met on `47ae10a8`, 11:33:48 to 11:33:59, exit 0, under the ticket
      `01797132828642610000-32088-4fb74f8577479939` (host-ticket-lines.md).
