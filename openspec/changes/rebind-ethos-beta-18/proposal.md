## Why

`.config/mise/config.toml` pins ETHOS 0.2.0-beta.17 through `"github:HengYangDS/ethos"`. ETHOS
0.2.0-beta.18 was published on 2026-12-22 at 13:51:32 UTC (21:51:32 local) as a pre-release, tagged
`v0.2.0-beta.18` (`a1512bc5`, peeling to `75c0a7def`; `gh api
repos/HengYangDS/ethos/releases/tags/v0.2.0-beta.18`). Its Changelog entry says it upgrades from
0.2.0-beta.17, 0.2.0-beta.16, 0.2.0-beta.15 and 0.2.0-beta.14.

What 0.2.0-beta.18 changes that bears on this repository (a selection; the release's own Changelog
entry at `v0.2.0-beta.18` is the full list):

- Two reporting obligations that change no verdict: `screen-output` names a source file that writes
  to standard output outside the `[screen] modules` declared in `.ethos/profile.toml`, and
  `structured-logging` names a file that writes to standard error outside them.
  `.ethos/profile.toml` accepts an optional `[screen]` section. The R-65 fleet scan of this
  repository's `dev` `6a4f77ff` (2026-12-22 21:51, ETHOS dev `31e7b19eb`; ETHOS repository
  `build/runtime/work/ux-conformance/fleet-gaps-20261222.md`) reports 0 `screen-output` and 0
  `structured-logging` gaps, so this Change adds no `[screen]` declaration.
- A gate's input key now keys the mode and name of every committed path for eight stated providers;
  a result recorded under the old key is not compared with the new one.
- `ethos lane restore-accepted` returns an accepted ref that stands at an unattested local commit to
  its latest attested accepted head.

The ETHOS repository management session asked, in its R-65 closeout, to raise this repository's pin
to 0.2.0-beta.18 and to check whether `.ethos/profile.toml` needs a `[screen]` declaration.

## What Changes

- In `.config/mise/config.toml`, move the GitHub entry's version from 0.2.0-beta.17 to
  0.2.0-beta.18, and lock it again with native `mise lock`; the lock keeps `lockfile_version = 3`
  and `provenance = "github-attestations"` on each of its three platforms.
- Check both generated pipelines against the 0.2.0-beta.18 common model with
  `ethos lane project --check`, and apply the previewed projection only for the drift it reports.
- Read what the paradigm reports on the lane head under 0.2.0-beta.18 and record every gap, or its
  absence; recheck the gate registry's comment about the shipped `skills` gate against installed
  0.2.0-beta.18.
- Point `docs/decisions/README.md`'s link to installed ETHOS's section "Decision records" at
  `v0.2.0-beta.18`.
- Run the `external-links` gate once on the lane's head, as Check in `CONTRIBUTING.md` asks of a
  Change that moves the locked ETHOS release.
- Record the move under `Unreleased` in `CHANGELOG.md`, and correct each entry that names
  0.2.0-beta.17 as the locked release.

**BREAKING**: none. No duty, route or contributor command changes.

Out of scope: the guidelines and every rule they state; the specifications; the gates; any gap that
a new obligation reports, which a later Change takes up from this Change's reading; the publication
to either Forge, the next release and the retirement of the Lane that follow the landing as
workflow, not as tasks.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None (`skip_specs`). `openspec/specs` (guidance-discovery, publication, verification) was searched
for Mise, the lock, the pin, the locked release, upgrades and external links. The verification
requirement "Verification is installed ETHOS's full proof" says installed ETHOS is what the
repository's locked Mise configuration installs and names no release. No other requirement touches
the tool supply.

## Duties

None. The act is moving the locked ETHOS release. The rules on it, all of them: Set up in
`CONTRIBUTING.md`, whose `mise run bootstrap` installs the locked release and whose commands run
under `mise exec --locked` or with Mise activated; Make a change in `CONTRIBUTING.md`, its five
steps (1 and 2 lane admission and prewrite, 3 the Change's artifacts and its `tasks.md`, 4 the
editing rules, 5 the `Unreleased` Changelog record); Check in `CONTRIBUTING.md`, which runs
`external-links` once on such a Change's lane head and checks the gate registry's expiry condition
against the installed product; and the verification requirement above. The charter and the topics
under `docs/` hold no rule on the tool supply (searched for Mise, the ETHOS release, the pin, the
lock and upgrade). These rules bind the repository's maintainer, not members or Agents doing Data
Department work, and this Change follows them without altering them.

## Impact

`.config/mise/config.toml`, `.config/mise/mise.lock`, `CHANGELOG.md`, `docs/decisions/README.md`,
the generated pipelines only where the projection check reports drift, and the repository family's
runtime selection.

- Compatibility, under the publication requirement "Versions follow the compatibility of the public
  surface": no duty, route or contributor command changes. This is a compatible change.
- The guidelines, the Skill and the declared peers stay as they are. `tasks.md` is the sole
  progress ledger.
