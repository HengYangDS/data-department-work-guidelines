## Why

The declaration `.config/ci/verification.toml:7` holds `[supply] mise_version = "2026.12.5"`, and
the newest stable `jdx/mise` release past the 24-hour cooldown is 2026.12.7, published
2026-12-12T11:45:03Z (`gh api repos/jdx/mise/releases?per_page=6`, read 2026-12-14 10:00 CST). Two
stable releases have landed since the line moved on 2026-12-08 — 2026.12.6 on 2026-12-09T11:49:48Z,
then 2026.12.7 — so GitHub's verification job installs a Mise two releases behind. The Monday supply
wave (T19, the department head's cadence of 2026-12-08) audited this repository at 09:51 today and
named this row beside the `jdx/mise-action` pin; the session that ran it offered the move to this
repository's own session, and this Change takes the Mise row here.

## What Changes

- Set `[supply] mise_version` in `.config/ci/verification.toml` to `2026.12.7` in place of
  `2026.12.5`.
- Regenerate both Forges' CI files through `ethos lane project`, so the generated `version:` line
  (`.github/workflows/ci.yml:33`) follows the declaration. The generated GitLab file carries no
  version line and does not change.
- Record the move in `CHANGELOG.md` under Changed, naming both releases it crosses and saying why
  nothing this repository declares is touched by them.
- Leave the `jdx/mise-action` SHA (`.github/workflows/ci.yml:31`) where it is: installed ETHOS
  0.2.0-beta.15 fixes it in its CI model
  (`ethos/resources/.config/ci/verification.cue:62`), and the workflow is generated from that model.
  An edit by hand is exactly the drift the check refuses; the pin moves when an ETHOS release
  carries a new SHA and this repository rebinds (D5).

## Capabilities

### New Capabilities

None. The CI installs a newer release of the same tool; no behaviour promised to readers, the
projects that cite the guidelines, or maintainers changes.

### Modified Capabilities

None. Searched `openspec/specs` (`git grep` for `2026.12`, `mise_version` and `Mise 2`) and found no
requirement that names a tool version. The verification specification states that verification is
installed ETHOS's full proof through the locked Mise configuration, and that continues to hold. The
2026-12-08 Change of the same kind read it the same way. `.openspec.yaml` sets `skip_specs`, and the
Changelog says so.

## Work duties

None. The act is moving the tool supply the repository's own hosted CI installs, and the rules on it
are the ones the 2026-12-08 Change of the same kind named: Set up in `CONTRIBUTING.md`, whose
`mise run bootstrap` installs the locked ETHOS release; Check in the same page, which runs
`mise run check` and the full proof; and the verification requirement "Verification is installed
ETHOS's full proof". The charter and the topics under `docs/` hold no rule on the tool supply
(`git grep -ni mise -- docs` finds no statement about it). Those rules bind the maintainer of the
repository, not members or Agents doing Data Department work, and this Change follows them without
altering them.

## Impact

- `.config/ci/verification.toml` (one value), the generated `.github/workflows/ci.yml` (one
  `version:` line) and `CHANGELOG.md`.
- Nothing else moves: `.config/mise/config.toml` still declares only `http:ethos` at 0.2.0-beta.15,
  `mise.lock` is not rewritten, and `min_version` stays `2026.10.14`.
