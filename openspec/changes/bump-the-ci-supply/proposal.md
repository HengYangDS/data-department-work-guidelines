## Why

The department head instructed on 2026-12-08 that every ETHOS-managed repository move its supply to
the latest stable release with a 24-hour cooldown. This repository's hosted CI installs the Mise
binary named in `.config/ci/verification.toml` (`[supply] mise_version = "2026.11.14"`), so that
line is the repository's supply and it is behind.

Measured at 2026-12-07T22:22Z (06:22 CST): `jdx/mise` releases `v2026.12.5` (2026-12-07T11:23Z),
`v2026.12.4` (2026-12-06T11:05Z) and older. With the 24-hour cooldown this repository already
declares (`minimum_release_age = "24h"` in `.config/mise/config.toml`), the newest eligible release
at that hour is **2026.12.4**; `2026.12.5` becomes eligible at 2026-12-08T11:23Z. The three GitHub
Actions the generated workflow pins were each checked the same way: `actions/checkout` and
`actions/upload-artifact` are already at their newest eligible releases; `jdx/mise-action` is at
v5.3.0 while v5.5.0 is eligible, but its commit pin lives in ETHOS's own CI model
(`resources/.config/ci/verification.cue:62`), not in this repository, so it is not this Change's to
move.

## What Changes

- Set `[supply] mise_version` to `2026.12.4` in `.config/ci/verification.toml`.
- Regenerate both Forges' CI files from the changed declaration through `ethos lane project`, so the
  generated `version:` line follows and `mise run check` sees no projection drift.
- Record the change in `CHANGELOG.md` under Changed, naming the version and the cooldown reason.

## Capabilities

### New Capabilities

None. No behaviour promised to readers, projects or maintainers changes; the CI installs a newer
patch level of the same tool.

### Modified Capabilities

None. The search covered `openspec/specs/verification/spec.md` (CI isolation and what the generated
workflow must contain), `openspec/specs/publication/spec.md` and
`openspec/specs/guidance-discovery/spec.md`; none states a tool version. `.openspec.yaml` sets
`skip_specs`, and the Changelog says so.

## Work duties

No duty changes.

## Impact

- `.config/ci/verification.toml`, the generated `.github/workflows/ci.yml` and `.gitlab-ci.yml`, and
  `CHANGELOG.md`. The paired `http:ethos` tool is unchanged; a pre-flight on an isolated copy of
  Mise 2026.12.4 read this repository's config and installed the locked ETHOS release, so the
  declaration is known to work with the new binary.
