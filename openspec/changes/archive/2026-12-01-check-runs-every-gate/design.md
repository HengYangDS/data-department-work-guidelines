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
repository selects nine gates (`plan-preview.json`, from `ethos prove --json` at `c5225c0f`); the
full proof plans the same nine (`full-plan-preview.json`, at `54095219`, which names them though a
full run refuses to preview without `--execute`). The gate registry and installed ETHOS stay the one
owner of which gates exist. A list of `--gate` flags in the task would be a second owner that drifts
when a gate is added or retired. `--full` or `--expect-head` would bind the run to the committed
tree, so it would not see an uncommitted edit; without either, each gate reads the working files
(installed ETHOS, `application/proof/host.py`: `exact = full or expect_head is not None`, and the
gate runner reads candidate source when the run is not exact). A host run issues no Attestation
either way.

### D2. Fastest first

The formatter's check runs first, then the generated-CI check, then the gates. Mise stops at the
first command that fails (`argtest/`), so a formatting error ends `check` before the gates
start.

### D3. No paths

Mise passes a task's arguments to its last command only. Before this change that was the
generated-CI check, which refuses paths; after it, the gate run, which takes none either. The
`usage` field of a Mise task could route paths to the formatter, but Mise 2026.11.16 renders them
as one bracketed list that the shell then splits on spaces: `"a b.md" c.md` arrived as `[a b.md,`
and `c.md]` (`argtest-usage/`). The whole check took 10 to 25 seconds in the measured runs
(`checks.md`), so `check` covers the whole repository and `fix` keeps paths.

### D4. Working edits

The gates read the working files: tracked files as they are on disk and non-ignored new files
(`source_kind: candidate` in the stored reports). In a throwaway clone the planned gates passed with
an uncommitted Markdown edit (`dirty-edit.json`), and `check` refused a broken link planted in an
edited tracked file and, in a separate run, one in a new file (`trials/broken-link-tracked.*`,
`trials/broken-link.*`). Contributing said that working and candidate links were not yet covered;
it now says that `check` covers them and that `--expect-head` checks the committed delivery.

## Risks / Trade-offs

- [`check` now takes 10 to 25 seconds instead of a few] → still under half a minute; a single gate
  stays available for a scoped concern. CPU time over wall time was 1.16 to 1.79 across the measured
  runs (`checks.md`, `measure.py`).
- [The link gate stops at the first target it cannot find] → in the run with two planted links it
  named only the one in the new file; a contributor fixes one and runs `check` again.
- [ETHOS may plan more gates later] → `check` follows without an edit here, which is D1's purpose;
  a gate that needs the network stays outside both proof sets, as the release link check does.
