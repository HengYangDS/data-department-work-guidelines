## Why

`.config/mise/config.toml` pins ETHOS 0.2.0-beta.16 through the GitHub entry
`"github:HengYangDS/ethos" = "0.2.0-beta.16"` (archived Change `rebind-ethos-beta-16`). ETHOS
0.2.0-beta.17 was published on 2026-12-20 at 14:22:14 UTC (22:22:14 local) as a pre-release, tagged
`v0.2.0-beta.17` (`gh api repos/HengYangDS/ethos/releases/tags/v0.2.0-beta.17`). Its Changelog entry
says it upgrades from 0.2.0-beta.16, 0.2.0-beta.15 and 0.2.0-beta.14.

The repair 0.2.0-beta.17 carries has run. On 2026-12-20, its attestation issued at 22:34:35 local,
`ethos lane repair-signature --corrections` under 0.2.0-beta.17 replaced the empty recorded email
of `aa62305a`, which the landing merge of `apply-audit-findings` had brought back into the accepted
history, and moved `dev`, `candidate/dev` and `main` from `3fa3b9c4` to `ddb26fae` (30 affected
commits rewritten to 25; `build/evidence/identity-repair-3fa3b9c4/apply.json`, `preview.json`). The
accepted pin still names 0.2.0-beta.16, so hosted CI would still run 0.2.0-beta.16.

What 0.2.0-beta.17 changes that bears on this repository (a selection; the release's own Changelog
entry at `v0.2.0-beta.17` is the full list):

- **Breaking, on Work Lanes:** a lane write by a caller whose agent runtime carries a session marker
  is admitted only when the lease's holder binding names that session. No tracked file of this
  repository changes; the rule governs how a lane is admitted on the installed release.
- The shipped common CI model gives the generated GitHub verification job's upload step the
  condition `!cancelled() && hashFiles(...) != ''` instead of `always()`. The projection check is
  the reading.
- The shipped Markdown lint floor sets `MD049` to `consistent` under `openspec/**`; the repository's
  formatter owns `openspec/**`.
- The paradigm reports three new obligations that change no verdict: `document-metadata-keys`,
  `decision-record-form` and `positive-contract`. This Change reads what they report on its head.
- `docs/governance/docs-registry.md` keeps its section "Decision records" at the new tag, the
  section `docs/decisions/README.md` links at `v0.2.0-beta.16`.

## What Changes

- In `.config/mise/config.toml`, move the GitHub entry's version from 0.2.0-beta.16 to
  0.2.0-beta.17, and lock it again with native `mise lock`; the lock keeps `lockfile_version = 3`
  and `provenance = "github-attestations"` on each of its three platforms.
- Accept the 0.2.0-beta.17 runtime that `hook install` selected on the repair lane, through the
  successor receipt pinned to 0.2.0-beta.16.
- Check both generated pipelines against the 0.2.0-beta.17 common model with
  `ethos lane project --check`, and apply the previewed projection only for the drift it reports.
- Point `docs/decisions/README.md`'s link to installed ETHOS's section "Decision records" at
  `v0.2.0-beta.17`.
- Run the `external-links` gate once on the lane's head, as Check in `CONTRIBUTING.md` asks of a
  Change that moves the locked ETHOS release; recheck the gate registry's comment about the shipped
  `skills` gate against installed 0.2.0-beta.17, as the same section asks.
- Record the move under `Unreleased` in `CHANGELOG.md`, and correct each entry that names
  0.2.0-beta.16 as the locked release.

Out of scope: the guidelines and every rule they state; the specifications; the gates; any gap that
a new obligation reports, which a later Change takes up from this Change's reading; the publication
to either Forge, the next release and the retirement of the lanes and proposal refs that follow the
landing as workflow, not as tasks.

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
  surface": no duty, route or contributor command changes. This is a compatible change; the next
  edition is already a minor one.
- The guidelines, the Skill and the declared peers stay as they are. `tasks.md` is the sole
  progress ledger.
