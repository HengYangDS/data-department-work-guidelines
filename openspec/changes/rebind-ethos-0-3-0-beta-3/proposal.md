## Why

ETHOS 0.3.0-beta.3 was published on 2026-12-28 at 04:17:54 UTC as a pre-release, tagged
`v0.3.0-beta.3` (annotated tag `c7beccb8`, peeling to `0c8543b5`), with the release declaration
`ethos-0.3.0-beta.3.mise.toml`. The owner's rule R-68 asks every governed repository to move its
pin to each new ETHOS release at once. This release carries the fix of Change
`rebuild-tag-original-qualification`: `ethos publish --rebuild` publishes a re-created release
tag bound by a re-tag receipt or an applied rebuild on the proof its original release record
embeds, instead of judging the tag commit's CHANGELOG under today's heading grammar; a tag no
receipt or rebuild binds keeps today's policy. DR-0013 step 3 waits on this release. This
repository pins ETHOS 0.3.0-beta.2 as its only mise tool; no third-party supply lags.

## What Changes

- Move `"github:HengYangDS/ethos"` in `.config/mise/config.toml` from 0.3.0-beta.2 to
  0.3.0-beta.3 and regenerate `.config/mise/mise.lock` with native `mise lock` for the three
  declared platforms.
- Rebind the repository runtime to 0.3.0-beta.3 through `ethos hook install`.
- Record the move under `Unreleased` in `CHANGELOG.md`.
- Regenerate the generated GitHub workflow `.github/workflows/ci.yml`: the 0.3.0-beta.3 CI
  model pins `jdx/mise-action` v5.7.0 (`c722c743`) where 0.3.0-beta.2 pinned v5.3.0
  (`924e7c58`), so the projection check reports that one line as drift.

**BREAKING**: none. No document, gate or profile section changes.

Out of scope: the release of a new guidelines version; any document in `docs/`; the
publication to the forges and the Lane's retirement, which follow landing.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. The toolchain specification names the product and how its version is declared, not the
release; `.openspec.yaml` sets `skip_specs: true`.

## Impact

`.config/mise/config.toml`, `.config/mise/mise.lock`, `CHANGELOG.md`, `.github/workflows/ci.yml`,
and the host's runtime binding.
