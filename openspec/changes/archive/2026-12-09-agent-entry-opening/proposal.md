## Why

Installed ETHOS 0.2.0-beta.14 declares one opening paragraph for every governed `AGENTS.md`: use
the installed ETHOS product, follow `ethos status --json` and the guidance it reports, keep OpenSpec
as the owner of Change intent, and obtain an `ethos lane prewrite` decision before changing tracked
files (`agents_entry` in `src/ethos/contracts/paradigm/paradigm.toml` at `v0.2.0-beta.14`). The
repository's paradigm report under that release names this repository's entry
(`repository_paradigm_agents_entry:AGENTS.md`, read 2026-12-09 14:25 on `0bee667d` and recorded in
the archived Change `rebind-ethos-beta-14`), because its opening lacks the paragraph. The
obligation reports and blocks nothing now. The department head asked on 2026-12-09 that it be
answered now.

The paradigm reads an entry's opening as the text after its title up to its first section heading;
an entry with no section heading, like this one, opens at its first block alone
(`document_opening` in `src/ethos/repository/paradigm/gap.py` at `v0.2.0-beta.14`). So the paragraph
must be the entry's first paragraph.

## What Changes

- `AGENTS.md` opens with the paragraph that installed ETHOS declares, word for word. The entry keeps
  its title and its pointer to the task map at the release a project names.
- The entry's own sentence "To change this repository, run `ethos status --json` from the intended
  worktree, follow its result, and read Contributing" keeps only its pointer to Contributing: the
  declared paragraph now says to run and follow `ethos status`.
- The `Unreleased` Changelog entry that says the Agent entry "only points the way" changes to say
  what the entry now holds, as Contributing asks of a statement a change makes untrue.

Out of scope: the README's sentence that Agents start at the Agent entry, and the human–AI
collaboration topic's, which stay true; the steps in Contributing; and any other paradigm
obligation.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `openspec/specs` was searched for the Agent entry, `AGENTS.md`, entries and the maintainer
entry. The guidance-discovery requirement "Readers reach the owning section from one entry" asks for
bounded Agent entries that each lead to the one task map, with Contributing the one maintainer
entry. The entry still leads to the task map, adds no topic inventory and no maintainer procedure
of its own, and points maintainers to Contributing, so the requirement holds unchanged and
`.openspec.yaml` sets `skip_specs: true`.

## Duties

None of members or Agents doing Data Department work. The act whose rules it shares is changing this
repository; a reader who changes nothing is not bound by it. The rules on that act are these, all of
them: Make a change in `CONTRIBUTING.md`, whose steps 1 and 2 already ask for `ethos status --json`
and a passing `ethos lane prewrite` decision; the README's sentence that a change to this repository
reads Contributing and that Agents start at the Agent entry; the human–AI collaboration topic's
sentence that repository Agents also start at the Agent entry (`docs/human-agent.md`); and the task
map's sentence that OpenSpec and ETHOS own repository change authority (`docs/README.md`). The
charter and the other topics hold no rule on changing the repository (searched for `prewrite`,
`ethos status`, the Agent entry and `AGENTS.md`). The declared paragraph adds no step those rules do
not already ask, and it is installed ETHOS's text, not a restatement composed here.

## Impact

`AGENTS.md` and `CHANGELOG.md`. No check, gate, specification or topic changes. `tasks.md` is the
sole progress ledger.
