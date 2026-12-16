## Why

`.config/mise/config.toml` selects ETHOS 0.2.0-beta.15 through `[tools."http:ethos"]` and its
`.platforms` sub-table, the release's own declaration copied when the repository moved to it on
2026-12-13 (archived Change `rebind-ethos-beta-15-and-relicense`). ETHOS's distribution now names
one form for an adopter: the bare GitHub entry with install-time provenance verification. The
department head ordered the move once `dmgr` had proved it (2026-12-16 13:45:40, relayed by the
host's tool-supply session), and at 18:29:34 ordered the eight remaining repositories, this one
included, moved now, in a Change of its own, not with the next ETHOS rebind (relayed by the same
session). `dmgr`'s Change `ethos-github-pin` landed on its `main` at `fbd1cf355`; its model commit is
`046943c73`.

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
`mise exec --locked` unchanged; the next ETHOS rebind; the repair of commit `aa62305a`, which
waits for the ETHOS release that can name its empty address; and the host's `http-ethos`
installation, which the tool-supply session removes after every adopter has moved.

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

None. The act is changing how the repository's locked Mise configuration names ETHOS. The rules on
it, all of them: Set up in `CONTRIBUTING.md`, whose `mise run bootstrap` installs the locked
release and whose commands run under `mise exec --locked`; Check, which asks for the
`external-links` gate when a Change moves the locked release, which this one does not; and the
verification requirement above. The charter and the topics under `docs/` hold no rule on the tool
supply (searched for Mise, the pin, the lock and provenance). These bind the repository's
maintainer, not members or Agents doing Data Department work, and this Change follows them without
altering them.

## Impact

`.config/mise/config.toml`, `.config/mise/mise.lock` and `CHANGELOG.md`. A contributor's
`mise run bootstrap` and every CI job's `mise install --locked` now verify each archive against the
release's GitHub artifact attestation as well as its checksum, which needs GitHub's API. The
guidelines, the Skill and the declared peers stay as they are. `tasks.md` is the sole progress
ledger.
