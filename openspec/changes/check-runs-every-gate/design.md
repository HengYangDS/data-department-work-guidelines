# Design

## Context

See proposal.md for why. Read at DDWG `c5225c0f` with installed ETHOS 0.2.0-beta.12; the trials'
outputs are in `build/evidence/check-runs-every-gate/`.

## Goals / Non-Goals

**Goals:** one command before a commit runs every check that the proof would run on the same
source, writes nothing and stays cheap enough to run on each edit.

**Non-Goals:** a gate list kept by DDWG; any change to CI or to the full proof; checking selected
paths only.

## Decisions

### D1. Installed ETHOS selects the gates

`check` calls `ethos prove --host --execute --json` without `--gate`. ETHOS's plan for this
repository selects the nine gates of the full proof (`plan-preview.json`, from `ethos prove --json`
at `c5225c0f`). The gate registry and installed ETHOS stay the one owner of which gates exist. A
list of `--gate` flags in the task would be a second owner that drifts when a gate is added or
retired. `--full` would run under the repository's proof slot and issue an Attestation, which a
check before each commit does not need.

### D2. Fastest first

The formatter's check runs first, then the generated-CI check, then the gates. Mise stops at the
first command that fails (tried in a scratch task), so a formatting error ends `check` before the
gates start.

### D3. No paths

Mise passes a task's arguments to its last command only. Before this change that was the
generated-CI check, which refuses paths; after it, the gate run, which takes none either. The
`usage` field of a Mise task could route paths to the formatter, but it passes them as one
shell-quoted string that the command line splits on spaces (tried in a scratch task). The whole
check took 10 to 25 seconds in the trials, so `check` covers the whole repository and `fix` keeps
paths.

### D4. Working edits

The gates run on the working tree. In a throwaway clone with an uncommitted Markdown edit, the
planned gates passed (`dirty-edit.json`). Contributing keeps its note that the link gate checks
committed delivery.

## Risks / Trade-offs

- [`check` now takes 10 to 25 seconds instead of a few] → still under half a minute; a single gate
  stays available for a scoped concern. CPU time over wall time was 1.16 to 1.79 in the trials
  (`trials/`, `measure.py`).
- [ETHOS may plan more gates later] → `check` follows without an edit here, which is D1's purpose;
  a gate that needs the network stays outside both proof sets, as the release link check does.
