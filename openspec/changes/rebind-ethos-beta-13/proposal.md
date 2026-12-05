## Why

The repository declares and runs ETHOS 0.2.0-beta.12 (`.config/mise/config.toml`,
`.config/mise/mise.lock`). The department head asked that every governed repository run the latest
ETHOS release. 0.2.0-beta.13, tagged `v0.2.0-beta.13` on 2026-12-05, upgrades directly from
0.2.0-beta.12 and publishes its own Mise declaration. Its three platform checksums equal the
release's `SHA256SUMS` and the published asset digests (`gh release view v0.2.0-beta.13 --json
assets` and `gh release download`, read 2026-12-05).

What 0.2.0-beta.13 changes that bears on this repository (a selection; the release's own
Changelog entry is the full list):

- **BREAKING** in the release: ETHOS supports macOS and Linux only and publishes no Windows
  archive. The repository pins no Windows archive (`lockfile_platforms` in
  `.config/mise/config.toml`), and the release's declaration names the same three platforms, so
  nothing leaves the repository with Windows.
- The CI model that the repository's workflows are projected from pins `jdx/mise-action` v5.3.0,
  where it pinned v5.2.7. The GitHub workflow still pins v5.2.7's commit `b44d12e7`
  (`.github/workflows/ci.yml` line 31; `gh api repos/jdx/mise-action/commits/v5.2.7`), so the
  projection check under the new release is expected to report that one line as drift.
- The OpenSpec that ETHOS bundles moves from 2.0.0 to 2.3.0 (`package.json` at `v0.2.0-beta.13`;
  the locked console reports OpenSpec 2.3.0). Since 2.2.0, a Change whose MODIFIED requirement
  passes 500 characters, which the full proof already refused, is refused by OpenSpec's own
  validation before the proof. The skills change that 2.2.0 brought applies only where
  `.agents/skills/.openspec-target` exists, and this repository holds none.
- Each governed repository declares its own Python version, and the format check lays Python out
  at the repository's own Ruff target. The repository holds no Python and no Ruff carrier.
- The release's entry reports that its candidate was proved on disposable copies of the governed
  trees on the releasing host, with no new required gap and no new refusal against 0.2.0-beta.12.
  It does not name the trees, so this repository's own proof under the release decides.

## What Changes

- Replace the 0.2.0-beta.12 declaration in `.config/mise/config.toml` with the declaration
  published with 0.2.0-beta.13, keeping the `http:ethos` table form and the three platforms that
  the repository pins, and lock it again with native `mise lock`; the lock stays at version 3.
- Bind the repository family to the 0.2.0-beta.13 runtime through the locked console's
  `hook install`, keeping the 0.2.0-beta.12 runtime as the rollback.
- Check both generated pipelines against the 0.2.0-beta.13 common model with
  `ethos lane project --check`, and apply the previewed projection only for the drift it reports.
- Run the `external-links` gate once on the lane's head, as Check in `CONTRIBUTING.md` asks of a
  Change that moves the locked ETHOS release.
- Record the move under Changed in the Changelog's `Unreleased` section.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `openspec/specs` (guidance-discovery, publication and verification) was searched for Mise,
the locked release, version pins and external links. The verification requirement asks that the
locked Mise configuration install ETHOS and names no release, and no other requirement touches the
tool supply, so `.openspec.yaml` sets `skip_specs: true`.

## Duties

None. The act is moving the locked ETHOS release. The rules on it are these, all of them: Set up
in `CONTRIBUTING.md`, whose `mise run bootstrap` installs the locked release; Check in
`CONTRIBUTING.md`, which runs `external-links` once on such a Change's lane head; and the
verification requirement "Verification is installed ETHOS's full proof". The charter and the
topics under `docs/` hold no rule on the tool supply (searched for Mise, supply, the ETHOS release
and upgrade). These rules bind the maintainer of the repository, not members or Agents doing Data
Department work, and this Change follows them without altering them.

## Impact

`.config/mise/config.toml`, `.config/mise/mise.lock`, `CHANGELOG.md`, the generated pipelines only
where the projection check reports drift, and the repository family's runtime selection. The
declared peers, the guidelines and the Skill stay as they are. `tasks.md` is the sole progress
ledger.
