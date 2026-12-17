## Why

`.config/mise/config.toml` pins ETHOS 0.2.0-beta.15 through the GitHub entry
`"github:HengYangDS/ethos" = "0.2.0-beta.15"` (archived Change `ethos-github-pin`). ETHOS
0.2.0-beta.16 was published on 2026-12-17 at 03:41:53 UTC as a pre-release, tagged
`v0.2.0-beta.16` (`gh api repos/HengYangDS/ethos/releases/tags/v0.2.0-beta.16`). Its Changelog
entry says it upgrades from 0.2.0-beta.15 and 0.2.0-beta.14.

The department head's 「11.1.0 顺延」 of 2026-12-16 09:06 is recorded in
`build/evidence/owner-words.md` with 「修」 (02:20:12) and 「2 提前单独发」 (14:27:34) as
O1, O3 and O8. The record's reading of them, marked not confirmed, is that this repository's
next edition, 11.1.0, waits for the ETHOS release whose `lane repair-signature --corrections`
accepts an empty recorded email, and that the repository then binds that release, proves and
publishes before the edition. 0.2.0-beta.16 is that release: under `Fixed`, its Changelog says
a correction's `expected.email` may be empty.
The repair it allowed has run. On 2026-12-17 `lane repair-signature --corrections` under
0.2.0-beta.16 replaced the empty email of commit `aa62305a` and of the twelve commits after it, and
moved `dev`, `candidate/dev` and `main` from `f04845aa` to `aabd73e7`, whose tree is the same
(`build/evidence/identity-repair-aa62305a/apply.json`, `git rev-parse` of both trees). The
accepted pin still names 0.2.0-beta.15, so hosted CI would still run that release.

What 0.2.0-beta.16 changes that bears on this repository (a selection; the release's own Changelog
entry at `v0.2.0-beta.16` is the full list):

- The identity repair above, and ETHOS no longer writes `Name <>` itself: a lifecycle commit, the
  `commit-msg` hook and a release tag refuse an empty email.
- A reporting obligation, `pipeline-proof`, asks for a CI job that runs ETHOS's full proof on each
  Forge. Both pipelines here already run `ethos prove --host --execute --full --json`
  (`.github/workflows/ci.yml` line 42, `.gitlab-ci.yml` lines 35 and 64). This Change reads what
  the obligation reports.
- The common CI model pins the same `jdx/mise-action` commit, `924e7c58`, at both tags
  (`.config/ci/verification.cue` at `v0.2.0-beta.15` and `v0.2.0-beta.16`), which the GitHub
  workflow already pins (`.github/workflows/ci.yml` line 31). The projection check is the reading,
  not this comparison.
- `docs/governance/docs-registry.md` keeps its section "Decision records" at the new tag, the
  section `docs/decisions/README.md` links at `v0.2.0-beta.15`.

## What Changes

- In `.config/mise/config.toml`, move the GitHub entry's version from 0.2.0-beta.15 to
  0.2.0-beta.16, and lock it again with native `mise lock`; the lock keeps `lockfile_version = 3`
  and `provenance = "github-attestations"` on each of its three platforms.
- Keep the repository family on the 0.2.0-beta.16 runtime that `hook install` selected on this
  lane for the repair, with 0.2.0-beta.15 as the rollback.
- Check both generated pipelines against the 0.2.0-beta.16 common model with
  `ethos lane project --check`, and apply the previewed projection only for the drift it reports.
- Point `docs/decisions/README.md`'s link to installed ETHOS's section "Decision records" at
  `v0.2.0-beta.16`.
- Run the `external-links` gate once on the lane's head, as Check in `CONTRIBUTING.md` asks of a
  Change that moves the locked ETHOS release.
- Record the move under `Unreleased` in `CHANGELOG.md`, and correct each entry that names
  0.2.0-beta.15 as the locked release.

Out of scope: the guidelines and every rule they state; the specifications; the gates; any gap that
a new obligation reports, which a later Change takes up from this Change's reading; the
publication to either Forge, the edition 11.1.0 and the retirement of the lanes and proposal refs
that wait on the publication, which follow the landing as workflow, not as tasks.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `openspec/specs` (guidance-discovery, publication, verification) was searched for Mise, the
lock, the pin, the locked release, upgrades and external links. The verification requirement
"Verification is installed ETHOS's full proof" says installed ETHOS is what the repository's locked
Mise configuration installs and names no release. No other requirement touches the tool supply.
`.openspec.yaml` therefore sets `skip_specs: true`.

## Duties

None. The act is moving the locked ETHOS release. The rules on it, all of them: Set up in
`CONTRIBUTING.md`, whose `mise run bootstrap` installs the locked release and whose commands run
under `mise exec --locked` or with Mise activated; Make a change in `CONTRIBUTING.md`, its five
steps (1 and 2 lane admission and prewrite, 3 the Change's artifacts and its `tasks.md`, 4 the
editing rules, 5 the `Unreleased` Changelog record); Check in `CONTRIBUTING.md`, which runs
`external-links` once on such a Change's lane head; and the verification requirement above. The
charter and the topics under `docs/` hold no rule on the tool supply (searched for Mise, the ETHOS
release, the pin, the lock and upgrade). These rules bind the repository's maintainer, not members
or Agents doing Data Department work, and this Change follows them without altering them.

## Impact

`.config/mise/config.toml`, `.config/mise/mise.lock`, `CHANGELOG.md`, `docs/decisions/README.md`,
the generated pipelines only where the projection check reports drift, and the repository family's
runtime selection.

- Compatibility, under the publication requirement "Versions follow the compatibility of the public
  surface": no duty, route or contributor command changes. This is a compatible change; the next
  edition is already a minor one.
- The guidelines, the Skill and the declared peers stay as they are. `tasks.md` is the sole
  progress ledger.
