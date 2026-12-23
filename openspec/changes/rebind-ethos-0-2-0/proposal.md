## Why

`.config/mise/config.toml` pins ETHOS 0.2.0-beta.18 through `"github:HengYangDS/ethos"`. ETHOS
0.2.0 was published on 2026-12-23 at 05:15:52 UTC (13:15:52 local) as a stable release, tagged
`v0.2.0` (annotated tag `6273f463`, peeling to `4521849e`; `gh api
repos/HengYangDS/ethos/releases/tags/v0.2.0`), with 14 assets. Its Changelog entry says it
upgrades from 0.2.0-beta.18, 0.2.0-beta.16 and 0.2.0-beta.15. This repository moves to each new
ETHOS release as soon as it is published (owner decision D5).

What 0.2.0 changes that bears on this repository (the release's own Changelog entry at `v0.2.0`
is the full list):

- The product design contract gains a `CLI Surface` section: `--help` prints help on standard
  output and exits 0, a usage error writes its reason to standard error and exits 2, and each
  installed command answers `--version`. No verdict changes.
- The release pipeline admits a stable version tag `vX.Y.Z` and marks the GitHub release a
  prerelease only when the tag carries a prerelease suffix. This governs ETHOS's own releases,
  not this repository.
- ETHOS overrides `css-select` to 7.0.0 so its locked tree resolves `domutils` 4.1.2 instead of
  3.2.2, which five advisories published on 2026-12-22 affect up to 4.0.2. This is ETHOS's
  supply tree; this repository installs the release archives and declares no Node dependency.
- The stable release is cut without a release candidate and without the 72-hour and 7-day
  adopter observation the distribution specification requires; DR-0053 waives that stage
  evidence for 0.2.0 alone. The release lists what it does not qualify (rollback receipt, pin
  crossing, interruption recovery and uninstall while a consumer runs, GitLab-hosted CI and
  publication, Homebrew, Windows x64).
- 0.2.0 reports no new obligation on this repository, and no gate it shipped changes the reading
  this repository records.

This Change is the standing rebind after 0.2.0-beta.18 and before the next ETHOS release.

## What Changes

- In `.config/mise/config.toml`, move the GitHub entry's version from 0.2.0-beta.18 to 0.2.0,
  and lock it again with native `mise lock`; the lock keeps `lockfile_version = 3` and
  `provenance = "github-attestations"` on each of its three platforms.
- Converge the hook runtime to the installed 0.2.0 release with `ethos hook install` and read it
  back with `ethos status --json`.
- Check both generated pipelines against the 0.2.0 common model with `ethos lane project
  --check`, and apply the previewed projection only for the drift it reports.
- Read what the paradigm reports on the lane head under 0.2.0 and record every gap, or its
  absence; recheck the gate registry's comment about the shipped `skills` gate against installed
  0.2.0.
- Point `docs/decisions/README.md`'s link to installed ETHOS's section "Decision records" at
  `v0.2.0`.
- Run the `external-links` gate once on the lane's head, as Check in `CONTRIBUTING.md` asks of a
  Change that moves the locked ETHOS release.
- Record the move under `Unreleased` in `CHANGELOG.md`, and correct each entry that names
  0.2.0-beta.18 as the locked release.

**BREAKING**: none. No duty, route or contributor command changes.

Out of scope: the guidelines and every rule they state; the specifications; the gates; the
history rebuild and its record, which the next Change re-anchors; the publication to either
Forge, the next release and the retirement of the Lane that follow the landing as workflow, not
as tasks.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None (`skip_specs`). `openspec/specs` (guidance-discovery, publication, verification) was searched
for Mise, the lock, the pin, the locked release, upgrades and external links. The verification
requirement "Verification is installed ETHOS's full proof" says installed ETHOS is what the
repository's locked Mise configuration installs and names no release. No other requirement
touches the tool supply.

## Duties

None. The act is moving the locked ETHOS release. The rules on it, all of them: Set up in
`CONTRIBUTING.md`, whose `mise run bootstrap` installs the locked release and whose commands run
under `mise exec --locked` or with Mise activated; Make a change in `CONTRIBUTING.md`, its five
steps (1 and 2 lane admission and prewrite, 3 the Change's artifacts and its `tasks.md`, 4 the
editing rules, 5 the `Unreleased` Changelog record); Check in `CONTRIBUTING.md`, which runs
`external-links` once on such a Change's lane head and checks the gate registry's expiry
condition against the installed product; and the verification requirement above. The charter and
the topics under `docs/` hold no rule on the tool supply (searched for Mise, the ETHOS release,
the pin, the lock and upgrade). These rules bind the repository's maintainer, not members or
Agents doing Data Department work, and this Change follows them without altering them.

## Impact

`.config/mise/config.toml`, `.config/mise/mise.lock`, `CHANGELOG.md`, `docs/decisions/README.md`,
the generated pipelines only where the projection check reports drift, and the repository
family's runtime selection.

- Compatibility, under the publication requirement "Versions follow the compatibility of the
  public surface": no duty, route or contributor command changes. This is a compatible change.
- The guidelines, the Skill and the declared peers stay as they are. `tasks.md` is the sole
  progress ledger.
