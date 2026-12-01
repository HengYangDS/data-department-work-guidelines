# Proposal

## Why

A maintainer has three entries that point at each other: Contributing sends them to the governance
index before editing, the index sends them back to Contributing for commands, and the OpenSpec
workspace page is a third. The ten maintainer files (`CONTRIBUTING.md`, `AGENTS.md`, the four
pages under `docs/governance/`, `openspec/README.md`, `openspec/specs/README.md`,
`docs/decisions/README.md` and `openspec/config.yaml`) hold 911 lines (`wc -l` on `b8510106`),
Contributing 384 of them. The 2026-12-01 committee found the same facts stated in several of them,
51 clauses that say what a check does not prove, outside the topics and the Changelog, where one
positive rule in the charter already covers them, and history written into current rules
(`build/evidence/expert-committee-20261201-repo/synthesis.md` and `principles.md`, rows 5 and 10).
The plan the department head approved on 2026-12-01 makes Contributing the one maintainer entry,
within 150 lines, and the ten files at most 300 (`build/evidence/retrospectives/2026-12-01.md`,
item B3a).

Two retrospectives also found that accounts written from memory recur in commit messages and moved
rules, which no carrier covers (`build/evidence/retrospectives/2026-12-02.md`, recurring causes;
2026-12-01, row 15).

## What Changes

- `CONTRIBUTING.md` becomes the only maintainer entry, near 150 lines (design D6): set up, change,
  check, prove and land, release, retire downloads, and CI and runners. Where installed ETHOS gives the next command, it
  names that command and follows ETHOS's result instead of restating ETHOS's contract. It names a
  declared value by its role and links the declaration. It links the charter's fourth boundary,
  "Do not claim false completion", once, instead of the clauses that say what a check does not
  prove.
- **BREAKING** for links to them: `docs/governance/README.md`, `change-and-release.md`,
  `checks-and-ci.md`, `configuration.md`, `openspec/README.md` and `openspec/specs/README.md`
  retire. Each statement goes to its one owner: a procedure to Contributing, a promise to its
  specification, a value to its declaration, a reason to its decision record, a mechanism to
  installed ETHOS by link, and the spelling increment's exit condition to a comment in
  `.config/checks/vale/vale.ini`; a statement that only repeats its owner, denies, or narrates
  history leaves. The anchors of Contributing change with its sections.
- History leaves current rules: the clones before 8.0.0, the withdrawal of 2026-11-01 and the dated
  account of a platform decision stay in the Changelog, the decision records and Git.
- Contributing says to write each Change artifact from `openspec instructions`, to read the release
  steps afresh for each release, and that a commit message states only what its diff and cited
  sources show. The shared context in `openspec/config.yaml` also covers a moved or restated rule:
  it starts from the source sentence.
- Links to the retired pages move to their new owners: the task map, `docs/deliver.md`,
  `docs/evolve.md`, the decision register, DR-0004 and the Changelog's `Unreleased`. Released
  Changelog sections keep their text, with each retired path written as code rather than a link.
- A Changelog entry lists each retired path and where its content went.

Work duties of members and Agents: none is added, altered or removed. The task map and the two
topics that link the governance index (`docs/deliver.md`, `docs/evolve.md`) keep their duties and
change only the link.

Specifications: `openspec/specs` was searched for the governance index, Contributing, the OpenSpec
workspace and specification index, the configuration map, maintainer routes and the statements of
the retiring pages. guidance-discovery "Governance and decision reading follow the reader's task"
routes contributors through a repository governance entry; this change makes Contributing that
entry and retires the separate one, so the requirement is modified.

Out of scope: values such as branch names and the runner label written in prose, and the move of
`system/gates.toml` into the profile (the next Change, B3b); the reduction of the specifications
and the remaining transport traces in a specification scenario and two decision records (B3c); the
topics and the charter (B4); the archived Changes' wording.

The release that carries this change judges its SemVer step with the other `Unreleased` entries.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `guidance-discovery`: "Governance and decision reading follow the reader's task" makes
  Contributing the one maintainer entry, which leads to each boundary's owner and its procedure.

## Impact

`CONTRIBUTING.md`, `CHANGELOG.md`, `openspec/config.yaml`, `.config/checks/vale/vale.ini`,
`docs/README.md`, `docs/deliver.md`, `docs/evolve.md`, `docs/decisions/README.md` and
`docs/decisions/dr-0004-official-lifecycle.md`; six files removed.
