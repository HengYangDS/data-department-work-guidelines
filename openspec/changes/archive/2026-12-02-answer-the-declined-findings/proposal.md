# Proposal

## Why

The department head asked on 2026-12-02 that every review finding be fixed, minor ones included,
and that its other instances be found and fixed with it. Two Changes of that day had declined
findings that were right:

- `walk-the-task-map` (archived `2026-12-02-walk-the-task-map`): its reviewer read "Assess a
  period" as saying that the department head always assesses with the team lead, so the entry is
  open to that reading; "Frame a decision" names less than its section asks (ownership and
  constraints); the sub-entry "Stop or hand over" links a section whose handoff content sits in its
  subsection; and its Changelog entry does not name the entries it cut back.
- `observe-hosted-runs-with-ethos` (archived `2026-12-02-observe-hosted-runs-with-ethos`):
  Contributing says that a peer not yet published shows `no_run`, but installed ETHOS 0.2.0-beta.12
  shows `unknown` for a peer whose Forge gave no usable answer
  (`application/publication/hosted.py` lines 26 to 31), and it reports a run cancelled with no
  runner as `failed` (`adapters/mutation/publication/hosted_runs.py` line 49).

One more instance of the same kind: `name-who-approves-a-practice` made the department head or an
appointed guideline maintainer the one who admits and retires a practice (`docs/evolve.md` lines 36
to 38 and 45 to 47 at `1cc62bd8`), while the task map's "Improve a practice" still tells every
reader to admit a practice and retire one.

## What Changes

- The task map: "Frame a decision" also names ownership and constraints; "Assess a period" says
  who assesses whom without the misreading; "Stop or hand over" links the stop rule and the handoff
  subsection; "Improve a practice" routes the reader to propose a practice and says who admits and
  retires one.
- Contributing: the observation's states for an unanswered peer and for a cancel with no runner.
- The Changelog: the task map's entry names the entries it cut back and the new practice route.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. Searched `openspec/specs` on 2026-12-03 for task map, route, hosted,
observe, admit, practice, handoff and assess. Two requirements bear on the change and neither is
contradicted: guidance-discovery's "Readers reach the owning section from one entry" asks a rule
revision route to name its decision owner, which "Improve a practice" now does; publication's
versioning requirement counts stable routes in the public surface, and every old anchor stays. The
publication requirements on observing source jobs do not name the observation's states.

## Duties

- **Altered:** none; the task map and Contributing state no work duty of members.

## Impact

- `docs/README.md`, `CONTRIBUTING.md`, `CHANGELOG.md`.
- Declined again, each with its reason in `design.md`: repeating promotion's periods in its entry,
  renaming the released English name of D, and an evidence reference in an archived task.
