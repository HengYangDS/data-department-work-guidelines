## Why

ETHOS 0.3.0-beta.4 was published on 2027-01-02 at 11:10:03 UTC as a pre-release, tagged
`v0.3.0-beta.4`, with 14 assets; the local mise already installs it. The owner's rule R-68 asks
every governed repository to move its pin to each new ETHOS release at once. This release
brings the generated CI model to `jdx/mise-action` v5.8.0, adds the default forge template
set and the `document-role-home` reporting obligation, and accepts `style` in the commit
grammar. This repository pins ETHOS 0.3.0-beta.3 as its only mise tool.

## What Changes

- Move `"github:HengYangDS/ethos"` in `.config/mise/config.toml` from 0.3.0-beta.3 to
  0.3.0-beta.4 and regenerate `.config/mise/mise.lock` with native `mise lock` for the
  declared platforms.
- Rebind the repository runtime to 0.3.0-beta.4 through `ethos hook install` and re-render
  the generated CI projection through the lane project command when `mise run check` reports
  it.
- Record the move under `Unreleased` in `CHANGELOG.md`.

**BREAKING**: none. No document, gate or profile section changes.

Out of scope: any guidelines release version; any document in `docs/`.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. The toolchain specification names the product and how its version is declared, not the
release; `.openspec.yaml` sets `skip_specs: true`.

## Impact

`.config/mise/config.toml`, `.config/mise/mise.lock`, `CHANGELOG.md`, the generated CI
workflow if the projection changes, and the host's runtime binding.
