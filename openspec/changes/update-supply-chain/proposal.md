## Why

The department head asked on 2026-12-30 to update every supply-chain entry to its latest stable
release. `.config/ci/verification.toml` declares Mise 2026.12.7; jdx/mise released the stable
v2026.12.21 on 2026-12-28, past the 24-hour cooldown this repository declares.

## What Changes

- `.config/ci/verification.toml` sets `[supply] mise_version` to `2026.12.21`; `ethos lane
project` regenerates the generated GitHub workflow's `version` line from it.
- The `jdx/mise-action` pin (`c722c743`, v5.7.0) comes from the installed ETHOS CI model, not
  from a repository declaration; a local edit would be reported as projection drift, so this
  Change leaves it and asks ETHOS to follow v5.8.0 in the product.
- No requirement of a specification changes (`skip_specs`).

**BREAKING**: none.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None (`skip_specs: true`).

## Work duties

None. The supply serves the repository's own check and is not a department rule.

## Impact

`.config/ci/verification.toml`, the generated `.github/workflows/ci.yml`, `CHANGELOG.md`.
