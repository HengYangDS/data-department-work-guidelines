## Why

ETHOS 0.3.0-beta.2 was published on 2026-12-27 at 06:30:48 UTC as a pre-release, tagged
`v0.3.0-beta.2` (annotated tag `98945d50`, peeling to `86314cde`), with the release declaration
`ethos-0.3.0-beta.2.mise.toml`. The owner's rule R-68 asks every governed repository to move its
pin to each new ETHOS release at once. This release carries the pre-push hook fix of Change
`prepush-invocation-scope`: the hook validated the Attestation set again for every pushed ref, so
one push took about 134 seconds and exceeded the publication push timeout of about 125 seconds;
DR-0013 step 3 waits on this release. This repository pins ETHOS 0.3.0-beta.1 as its only mise
tool; no third-party supply lags.

## What Changes

- Move `"github:HengYangDS/ethos"` in `.config/mise/config.toml` from 0.3.0-beta.1 to
  0.3.0-beta.2 and regenerate `.config/mise/mise.lock` with native `mise lock` for the three
  declared platforms.
- Rebind the repository runtime to 0.3.0-beta.2 through `ethos hook install`.
- Record the move under `Unreleased` in `CHANGELOG.md`.

**BREAKING**: none. No document, gate or profile section changes.

Out of scope: the release of a new guidelines version; any document in `docs/`; the generated
pipelines, which follow the ETHOS model; the publication to the forges and the Lane's
retirement, which follow landing.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. The toolchain specification names the product and how its version is declared, not the
release; `.openspec.yaml` sets `skip_specs: true`.

## Impact

`.config/mise/config.toml`, `.config/mise/mise.lock`, `CHANGELOG.md`, and the host's runtime
binding.
