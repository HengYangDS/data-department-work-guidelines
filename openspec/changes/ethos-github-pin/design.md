# Design

## Context

The proposal states what moves and why. Today `.config/mise/config.toml` holds ETHOS as the
`http:ethos` table with three platform URLs and checksums, and `mise.lock` repeats it under the
`http` backend at `lockfile_version = 3`. Both Forges' jobs run `mise install --locked` and then
`mise exec --locked -- ethos prove`, so the pin is what CI runs; a local lane runs the runtime that
`ethos hook install` selected into the Git common directory, which the same release supplies.

## Goals / Non-Goals

**Goals:**

- Select ETHOS 0.2.0-beta.15 through the bare GitHub pin, and verify each archive against its
  release attestation when it is installed, locally and in CI.
- Keep the lock as `mise lock` writes it, with no value typed by hand.

**Non-Goals:**

- No version move.
- No other repair that `ethos lane repair-paradigm` plans.
- No change to the generated pipelines.

## Decisions

### Write the two lines by hand, not through `repair-paradigm --pin`

`dmgr`'s Change found that `ethos lane repair-paradigm --pin` plans the pin together with every other
paradigm repair of the repository in one patch, front matter included. This Change writes only the
pin and the setting, as `dmgr`'s commit `046943c73` did, so its review reads one subject.

### `mise lock` writes the lock

The checksums it writes are compared with those of the `http:ethos` entry they replace, which equal
the release's `SHA256SUMS` (checked 2026-12-13); a difference stops the Change. A trial lock of the
same declaration in a scratch directory on 2026-12-16 wrote equal checksums for all three platforms,
each with `provenance = "github-attestations"`.

### The lock keeps its format

`mise lock` rewrites the entries and keeps the file's `lockfile_version = 3`, the revision the
declared `min_version` and the CI supply's Mise 2026.12.7 already read; no `--upgrade` is run, so
the format does not move with the backend.

## Risks / Trade-offs

- [A runner cannot reach `api.github.com` or verify the attestation] → The proposal ref's hosted
  runs on GitHub and GitLab install the locked supply before the accepted ref moves; a failure
  stops the publication and is reported. The setting is not weakened to pass.
- [Anonymous API limits on a runner without a token] → `dmgr`'s pipelines passed with the instance's
  CI variables, which could not be read; whether a run with no token at all passes is unproved,
  and a refusal is read as the job's failure, not retried in a loop.
- [This head cannot reach GitHub's accepted branch] → GitHub's accepted branch refuses the local
  history that holds commit `aa62305a` (GH006). The Change lands locally and on every
  Forge that accepts it; GitHub's delivery waits for that commit's repair, and the Change states
  which Forge holds it.

## Migration Plan

The rollback is the `http:ethos` table and its lock entry, one commit back; the host keeps that
installation until every adopter has moved.
