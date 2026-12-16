## Why

`.config/mise/config.toml` selects ETHOS 0.2.0-beta.15 through `[tools."http:ethos"]` and its
`.platforms` sub-table, the release's own declaration copied when the repository moved to it
(archived Change `rebind-ethos-beta-15-and-relicense`). Installed ETHOS names one form for an
adopter, the GitHub entry `"github:HengYangDS/ethos" = "VERSION"`: in 0.2.0-beta.15,
`ethos/repository/release/pin.py` defines it as `PIN_KEY` and `bare_entry`, and keeps
`http:ethos` as `LEGACY_KEY`, "read only".

The department head decided on 2026-12-16 to move every repository that still uses the `http`
form once `dmgr` had proved the GitHub entry. Later the same day, after `dmgr`'s Change
`ethos-github-pin` landed, he ordered the remaining repositories, this one included, moved at once,
in a Change of their own rather than with the next ETHOS rebind.

## What Changes

- In `.config/mise/config.toml`, replace the `[tools."http:ethos"]` table and its `.platforms`
  sub-table with `"github:HengYangDS/ethos" = "0.2.0-beta.15"` under `[tools]`, add
  `locked_verify_provenance = true` to `[settings]`, and correct the comment that describes the
  declaration.
- Regenerate `.config/mise/mise.lock` with native `mise lock`. Its three platform entries then carry
  `provenance = "github-attestations"`; the lock's format revision stays as it is.
- Record the move under `Unreleased` in `CHANGELOG.md`.

The ETHOS version does not move. Out of scope: the guidelines and every rule they state; the
specifications; the gates; the generated pipelines, which call `mise install --locked` and
`mise exec --locked` unchanged; the next ETHOS rebind; the repair of commit `aa62305a`, whose
author and committer email are empty, which waits for an ETHOS release whose
`lane repair-signature` accepts that identity; and the host's `http-ethos` installation, which
its owner removes after every adopter has moved.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `openspec/specs` (guidance-discovery, publication, verification) was searched for Mise, the
lock, the pin, provenance, attestation and the ETHOS release. The verification requirement
"Verification is installed ETHOS's full proof" says installed ETHOS is what "the repository's
locked Mise configuration installs"; it names no backend or form, and that stays true. No other
requirement touches the tool supply. `.openspec.yaml` therefore sets `skip_specs: true`.

## Duties

None. The act is changing how the repository's locked Mise configuration names ETHOS and turning on
the provenance check of Mise for it. The rules on it, all of them: Set up in `CONTRIBUTING.md`,
whose `mise run bootstrap` installs the locked release and whose commands run under
`mise exec --locked`; Check, which asks for the `external-links` gate when a Change moves the locked
release, which this one does not, and which keeps the supply approvals of Mise with its own owner
and asks that an authorized risk decision on a supplied artifact name that artifact, which this
Change neither grants nor needs; and the verification requirement above. The charter and the topics
under `docs/` hold no rule on the tool supply (searched for Mise, the pin, the lock and provenance).
These bind the repository's maintainer, not members or Agents doing Data Department work, and this
Change follows them without altering them.

## Impact

`.config/mise/config.toml`, `.config/mise/mise.lock` and `CHANGELOG.md`.

- Compatibility, under the publication requirement "Versions follow the compatibility of the public
  surface": no duty, route or contributor command changes. `mise run bootstrap` and every command
  run under `mise exec --locked` keep their names and results; an install now also checks the
  archive's GitHub attestation. This is a compatible fix, a patch increment; the next edition is
  already a minor one.
- Installed ETHOS follows the accepted pin only in the GitHub form, so once `dev` carries it, hook
  transitions and adoption compare the selected runtime with the pin and name a mismatch; today
  both are the same 0.2.0-beta.15 build.
- The guidelines, the Skill and the declared peers stay as they are. `tasks.md` is the sole progress
  ledger.
