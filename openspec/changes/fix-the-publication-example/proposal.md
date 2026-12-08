## Why

`CONTRIBUTING.md:106` shows the GitHub proposal-ref publication as
`ethos publish --peer github --ref refs/heads/proposal/LANE --expect-head OID --json`. Run as
written on 2026-12-08 12:15 CST with this lane's head, the command refuses: verdict `block`, gap
`publication_remote_probe_required`, and its own `next` adds `--probe-remote`
(`build/evidence/fix-the-publication-example/probe-without-flag.json`). The same page's retirement
probe (`CONTRIBUTING.md:121`) and release publication (`CONTRIBUTING.md:154`) both carry the flag,
so one page states two commands for the same kind of read and only this one omits it.

## What Changes

- Add `--probe-remote` to the proposal-ref example on `CONTRIBUTING.md:106`.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. The search covered `openspec/specs/publication/spec.md` — the requirement "A governed
integration reaches both peers" and the history rules — `openspec/specs/guidance-discovery/spec.md`
and `openspec/specs/verification/spec.md`; none states a command line or a publication flag.
`.openspec.yaml` sets `skip_specs`, and the Changelog says so.

## Work duties

None. The act is correcting an instruction to maintainers. The rules on it are these, all of them:
"Make a change" step 4 in `CONTRIBUTING.md`, which requires each command a change adds or alters to
be checked against its installed `--help` — this Change did that, and `ethos publish --help` lists
`--probe-remote` as "Probe the declared peers' current refs" — and step 5, which records the change
under `Unreleased`. The charter and the topics under `docs/` hold no rule on the publication command
line (searched for publish, proposal and probe). These rules bind the maintainer of the repository,
not members or Agents doing Data Department work, and this Change follows them without altering
them.

## Impact

- `CONTRIBUTING.md` (one flag in one example) and `CHANGELOG.md` (one entry). No behaviour, workflow
  or generated file changes.
