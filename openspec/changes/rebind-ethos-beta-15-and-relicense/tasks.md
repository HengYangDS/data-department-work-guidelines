Every command named here is light, except the repository's check: it runs as the child of one host
ticket. No task changes a guideline, specification or gate.

## 1. Runtime

- [ ] 1.1 Replace the 0.2.0-beta.14 declaration in `.config/mise/config.toml` with the rows of
      `ethos-0.2.0-beta.15.mise.toml`, keeping linux-arm64, linux-x64 and macos-arm64, and lock it
      again with native `mise lock`. Done when each row equals the published row, each checksum equals
      `SHA256SUMS` and that archive's published digest, and the lock holds 0.2.0-beta.15 for those
      three platforms with no 0.2.0-beta.14 entry.
- [ ] 1.2 Install the locked supply with byte-code writing off, compare the installed runtime's files
      with its manifest, and bind the family to the 0.2.0-beta.15 runtime with `hook install`, keeping
      0.2.0-beta.14 as the rollback. Done when the selection names 0.2.0-beta.15 as current and
      0.2.0-beta.14 as rollback, and `ethos status --json` reads ready under the new runtime.
- [ ] 1.3 Check both generated pipelines with `ethos lane project --check --json` and apply the
      preview only for the drift it reports. Done when the check reports both projections conforming.

## 2. Licence and the affected step

- [ ] 2.1 Declare `license = "CC-BY-4.0"` under `[release]` in `.ethos/release.toml`, and read the
      paradigm's report for the licence obligation on the lane head. Done when the report shows no gap
      for the declaration.
- [ ] 2.2 Replace `LICENSE` with the CC BY 4.0 legal code fetched from
      `https://creativecommons.org/licenses/by/4.0/legalcode.txt` (18,657 bytes, sha256 `9ba9550a…`),
      and change `README.md`'s licence line to name CC BY 4.0 and link it. Done when the file's bytes
      equal the fetched original and the README line names the licence.
- [ ] 2.3 Set `license: CC-BY-4.0` in `.agents/skills/data-department-work/SKILL.md` and copy the
      `digest` the `skills` gate reports into `package.toml`'s `expected_digest`. Done when the gate
      passes with the new digest.
- [ ] 2.4 In `CONTRIBUTING.md` step 3 of "Publish a release", drop `--tag vX.Y.Z` and say the tag name
      derives from the committed `VERSION`. Done when the step names no `--tag` and the command it
      gives is the one 0.2.0-beta.15 accepts (`ethos land --release --help` at the installed release).
- [ ] 2.5 Record the move and the licence under `Unreleased` in `CHANGELOG.md`, and correct the entry
      that names the release this repository runs. Done when the entry names 0.2.0-beta.15 and the
      licence change, and names no other release as the one the repository runs.

## 3. Verify

- [ ] 3.1 Run the `external-links` gate once on the lane's head, as Check in `CONTRIBUTING.md` asks of
      a Change that moves the locked release. Done when its result is recorded here.
- [ ] 3.2 Run the repository's check under one host ticket. Done when `mise run check` passes on the
      commit it names.
