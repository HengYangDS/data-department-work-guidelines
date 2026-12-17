# Design

## Context

The proposal states what moves and why. Before this Change, `.config/mise/config.toml` holds ETHOS
as the `http:ethos` table with three platform URLs and checksums, and `mise.lock` repeats it under
the `http` backend at `lockfile_version = 3`. Both Forges' jobs run `mise install --locked` and
then `mise exec --locked -- ethos prove`, so the pin is what CI runs. CI runs only on ARM macOS
(`.config/ci/verification.toml`), so no run here installs the Linux entries. A local lane runs the
runtime that `ethos hook install` selected into the Git common directory. Installed 0.2.0-beta.15
reads that selection against the accepted pin only in the GitHub form
(`ethos/adapters/repo/runtime/pin_selection.py`, `follow_accepted_pin`): with the `http` form it
reports `runtime_pin_absent` and follows nothing.

## Goals / Non-Goals

**Goals:**

- Select ETHOS 0.2.0-beta.15 through the GitHub entry, and check each archive against its release
  attestation when it is installed, locally and in CI.
- Keep the lock as `mise lock` writes it, with no value typed by hand.

**Non-Goals:**

- No version move.
- No other repair that `ethos lane repair-paradigm` plans.
- No change to the generated pipelines.

## Decisions

### Write the two lines by hand, not through `repair-paradigm --pin`

`dmgr` found, and this Change did not preview here, that `ethos lane repair-paradigm --pin` plans
the pin together with every other paradigm repair of a repository in one patch, front matter
included (`openspec/changes/archive/2026-12-16-ethos-github-pin/design.md` in `dmgr` at
`fbd1cf355`). This Change writes only the entry and the setting, as `dmgr`'s commit `046943c73`
did, so its review reads one subject.

### `mise lock` writes the lock

The checksums it writes are compared with those of the `http:ethos` entry they replace, which
equal the release's `SHA256SUMS` (archived Change `rebind-ethos-beta-15-and-relicense`, task 1.1);
a difference stops the Change.

### The lock keeps its format

`mise lock` rewrites the entries and keeps the file's `lockfile_version = 3`, the revision that
Mise 2026.9.16 introduced and that the declared `min_version` and the CI supply's Mise 2026.12.7
already read. No `--upgrade` is run, so the format does not move with the backend.

## Risks / Trade-offs

- [A hosted install cannot fetch or verify the attestation] → Neither job passes a token to its
  install step: GitHub's `jdx/mise-action` keeps `github_token` inside the action unless
  `persist_github_token` is set, which `.github/workflows/ci.yml` does not set, and GitLab's jobs
  move `MISE_CONFIG_DIR`, so the global `github.credential_command` is not read. The install
  therefore reaches GitHub's API anonymously. Whether that passes is unproved here; the first
  hosted run of this head on each Forge is the observation. A failure stops the publication and is
  reported, and the setting is not weakened to pass.
- [The Linux entries are not checked here] → `mise lock` fully verifies only the current platform,
  and no CI job installs Linux, so the attestation of the linux-arm64 and linux-x64 entries is
  unproved; their checksums equal the release's.
- [GitLab sees the new lock first on `dev`] → `CONTRIBUTING.md` asks for a proposal ref only on
  GitHub, so GitLab's first install with this lock runs on its accepted branch.
- [This head cannot reach GitHub's accepted branch] → GitHub's accepted branch refuses the local
  history that holds commit `aa62305a` (GH006, in `ethos publish`'s failure records of 2026-12-15
  and 2026-12-16). Neither Forge receives the history before that commit is repaired, so that
  GitLab's published history is not rewritten afterwards. The Change lands locally; its
  publication follows the repair.

## Migration Plan

The rollback reverts commit `08e580ac`; the host keeps the `http-ethos` installation until every
adopter has moved.
