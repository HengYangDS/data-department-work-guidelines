## Why

This morning's Change moved `[supply] mise_version` from `2026.11.14` to `2026.12.4` because the
24-hour cooldown the department head set on 2026-12-08 made `2026.12.5` ineligible at that hour. He
then instructed at 14:39 on 2026-12-08: 「把 12.5 也升上去」. At that moment `v2026.12.5` was 19 hours
21 minutes old, so this Change takes it inside the cooldown, on his word, and records the exception
rather than leaving a reader to wonder why the rule did not apply.

Measured through `gh api repos/jdx/mise/releases/tags/v2026.12.5` at 14:42 CST: the release is
`2026-12-07T11:23:31Z`, its body names one behaviour — mise now warns when a file task has `#USAGE`
lines it ignores, because it reads only the first block of them — and one registry addition,
`tgrep`. It names no breaking change. This repository's Mise tasks carry no `#USAGE` lines
(`.config/mise/config.toml` searched), so the new warning has nothing to report here.

## What Changes

- Set `[supply] mise_version` to `2026.12.5` in `.config/ci/verification.toml`.
- Regenerate both Forges' CI files through `ethos lane project`, so the generated `version:` line
  follows.
- Record the move in `CHANGELOG.md` under Changed, naming the cooldown and why this move precedes it.

## Capabilities

### New Capabilities

None. The CI installs a newer release of the same tool; no behaviour promised to readers, projects or
maintainers changes.

### Modified Capabilities

None. The search covered `openspec/specs/verification/spec.md`, `openspec/specs/publication/spec.md`
and `openspec/specs/guidance-discovery/spec.md`; none states a tool version. `.openspec.yaml` sets
`skip_specs`, and the Changelog says so.

## Work duties

None. The act is moving the tool supply the repository's own CI installs, and the rules on it are the
same three this morning's Change named: Set up in `CONTRIBUTING.md`, whose `mise run bootstrap`
installs the locked ETHOS release; Check in `CONTRIBUTING.md`, which runs `mise run check` and the
full proof; and the verification requirement "Verification is installed ETHOS's full proof". The
charter and the topics under `docs/` hold no rule on the tool supply (searched for Mise, supply and
upgrade). They bind the maintainer of the repository, not members or Agents doing Data Department
work, and this Change follows them without altering them.

## Impact

- `.config/ci/verification.toml`, the generated `.github/workflows/ci.yml` (one `version:` line) and
  `CHANGELOG.md`. The paired `http:ethos` release is unchanged, and the `jdx/mise-action` pin stays
  with installed ETHOS's model.
