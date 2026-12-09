## Why

The repository declares and runs ETHOS 0.2.0-beta.13 (`.config/mise/config.toml`,
`.config/mise/mise.lock`). The department head asked that every governed repository run the latest
ETHOS release, and on 2026-12-09 that this move go ahead now. 0.2.0-beta.14, tagged
`v0.2.0-beta.14` and published on 2026-12-07 at 06:06 UTC, is the latest (`gh release list --repo
HengYangDS/ethos`, read 2026-12-09 14:05), and its Changelog entry says it upgrades from
0.2.0-beta.13. It publishes its own Mise declaration, `ethos-0.2.0-beta.14.mise.toml`, whose bytes
equal the asset's published digest, and whose three platform checksums equal the release's
`SHA256SUMS` and each archive's published digest (`gh release view v0.2.0-beta.14 --json assets`
and `gh release download`, read 2026-12-09 14:05 and 14:07).

What 0.2.0-beta.14 changes that bears on this repository (a selection; the release's own Changelog
entry at `v0.2.0-beta.14` is the full list):

- **BREAKING** in the release: ETHOS itself no longer runs on Python 3.12 or 3.13. The repository
  holds no Python, and the released archive carries the Python runtime that its console launches
  (`ethos/bin/ethos` of the installed 0.2.0-beta.13 archive, read 2026-12-09 14:14).
- **BREAKING** in the release: `ethos land --release` derives its tag from `VERSION`. The release
  steps in `CONTRIBUTING.md` sign the tag and publish it with `ethos publish`, and do not call
  `ethos land --release`.
- The paradigm reports two new obligations that a governed repository meets in its own files: one
  changelog preamble sentence, and one opening paragraph of `AGENTS.md`. Both report and block
  nothing. This Change only reads what they report.
- The release's own declaration names the same three platforms as `lockfile_platforms`, and the
  common CI model pins the same `jdx/mise-action` commit, `924e7c58`, at both tags
  (`.config/ci/verification.cue` at `v0.2.0-beta.13` and `v0.2.0-beta.14`), which the GitHub
  workflow already pins (`.github/workflows/ci.yml` line 31). This Change's projection check is the
  reading, not this comparison.

## What Changes

- Replace the 0.2.0-beta.13 declaration in `.config/mise/config.toml` with the declaration
  published with 0.2.0-beta.14, keeping the `http:ethos` table form and the three platforms that
  the repository pins, and lock it again with native `mise lock`; the lock stays at version 3.
- Bind the repository family to the 0.2.0-beta.14 runtime through the locked console's
  `hook install`, keeping the 0.2.0-beta.13 runtime as the rollback.
- Check both generated pipelines against the 0.2.0-beta.14 common model with
  `ethos lane project --check`, and apply the previewed projection only for the drift it reports.
- Run the `external-links` gate once on the lane's head, as Check in `CONTRIBUTING.md` asks of a
  Change that moves the locked ETHOS release.
- Change the `Unreleased` Changelog entry that names the ETHOS release the repository runs, which
  this move makes untrue, so that it names 0.2.0-beta.14.

Out of scope: the changelog preamble and the `AGENTS.md` opening that the new obligations report,
which a later Change takes up from this Change's reading; the licence declaration, which waits for
the release that reads it, since 0.2.0-beta.14 reports a `license` key under `[release]` as one
that no reader consults (`RELEASE_KEYS` in `src/ethos/contracts/branch/roles.py` and
`src/ethos/repository/paradigm/release.py` at `v0.2.0-beta.14`); and every guideline,
specification, Skill, gate and declared command.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `openspec/specs` (guidance-discovery, publication and verification) was searched for Mise,
the locked release, version pins, upgrades and external links. The verification requirement
"Verification is installed ETHOS's full proof" asks that the locked Mise configuration install
ETHOS and names no release, and no other requirement touches the tool supply, so `.openspec.yaml`
sets `skip_specs: true`.

## Duties

None. The act is moving the locked ETHOS release. The rules on it are these, all of them: Set up
in `CONTRIBUTING.md`, whose `mise run bootstrap` installs the locked release; Check in
`CONTRIBUTING.md`, which runs `external-links` once on such a Change's lane head; and the
verification requirement "Verification is installed ETHOS's full proof". The charter and the
topics under `docs/` hold no rule on the tool supply (searched for Mise, the ETHOS release, the
locked release, the tool supply and upgrade). These rules bind the maintainer of the repository,
not members or Agents doing Data Department work, and this Change follows them without altering
them.

## Impact

`.config/mise/config.toml`, `.config/mise/mise.lock`, `CHANGELOG.md`, the generated pipelines only
where the projection check reports drift, and the repository family's runtime selection. The
declared peers, the guidelines and the Skill stay as they are. `tasks.md` is the sole progress
ledger.
