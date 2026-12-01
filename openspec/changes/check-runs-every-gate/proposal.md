# Proposal

## Why

`mise run check`, the command Contributing gives for an uncommitted edit, runs only the formatter's
check and the generated-CI check (`.config/mise/config.toml`). The nine gates that the proof runs
are left to a contributor who remembers each one. On 2026-11-30 a plain YAML scalar with `: ` made
`openspec/config.yaml` unparsable; `check` reported it conforming and only `openspec validate`
refused it. On 2026-12-01 a second `### Changed` heading broke the Changelog's lint while `check`
passed, and the same YAML slip recurred and was caught because the file was parsed by hand right
after the edit (the retrospectives of those days, `build/evidence/retrospectives/`).

Contributing also says that source paths limit `check`. Given a path, `check` exits 2: Mise passes a
task's arguments to its last command only, the generated-CI check, which refuses them
(`build/evidence/check-runs-every-gate/check-with-path-2.out`, run at `c5225c0f`).

## What Changes

- After its two checks, `check` runs the gates that installed ETHOS plans for this repository, on
  this host and without proof authority: `ethos prove --host --execute --json`. Installed ETHOS
  selects them; today they are the nine gates that the full proof also plans (`plan-preview.json`,
  `full-plan-preview.json`). The gates read the working files. `check` still writes no source.
- `check` takes no source paths; `fix` keeps them. Contributing and the configuration page say so,
  and the route for an uncommitted edit in Contributing becomes the one command. The paragraphs on
  the Skill digest and on local links say what `check` now covers.

Work duties of members and Agents: none is added, altered or removed.

Specifications: `openspec/specs` was searched for the check task, formatting, working edits and
verification commands. verification "Proof uses only installed shared checks" makes the full host
graph the one verification command, locally and on each Forge, and admits no repository gate or
command into it. `check` adds neither: it runs the gates of that graph on working files as a look
before a commit, is not a second verification command, and does not replace the full proof, which
CI and the proof slot still run. quality "Local references resolve to delivered source" asks links
to resolve to tracked or non-ignored candidate source; `check` now runs the link gate on exactly
those files. verification
"Current commands and CI names remain executable" asks documented commands to work with the
installed CLI; this change removes a documented use that fails. Neither requirement is contradicted
or narrowed, so `skip_specs` is set.

Out of scope: a native ETHOS command for every fast gate, which DDWG has requested from ETHOS; the
rest of the per-gate paragraphs in Contributing beyond the two named above, which a later Change
that shortens Contributing takes up; CI, which runs the full proof and not `check`.

On its own this change would make a minor edition: a documented command does more.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None.

## Impact

`.config/mise/config.toml`, `CONTRIBUTING.md`, `docs/governance/configuration.md` and
`CHANGELOG.md`. The generated CI files do not change.
