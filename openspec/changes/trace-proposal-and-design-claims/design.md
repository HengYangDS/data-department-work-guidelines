## Context

See proposal.md. `openspec/config.yaml` already holds the repository's rules for each artifact, and
`openspec instructions proposal|design --change <id> --json` returns them under `rules` to whoever
writes the artifact (run on this Change). A rule placed there therefore reaches every writer,
person or Agent, at the moment of writing, without a second document.

## Goals / Non-Goals

**Goals:**

- A proposal says which current requirements it contradicts or narrows, and what it searched,
  before review rather than after.
- A design's figures come from their sources, named, in every revision.

**Non-Goals:**

- A check that enforces either rule: the OpenSpec gate validates structure, not whether a search
  was thorough; review still judges that.
- Rewriting archived Changes.

## Decisions

- **Put the rules in the OpenSpec configuration.** It is the native owner of artifact rules, and
  OpenSpec delivers it with each artifact's instructions. Rejected: a paragraph in `CONTRIBUTING.md`
  or `openspec/README.md`, which a writer reads only by choice; a memory or habit of one session,
  which does not reach another writer and, as the proposal shows, did not hold even in the session
  that formed it.
- **Ask for the search and its scope.** No fixed list of requirements can know a future change, so
  the rule asks for a search of `openspec/specs` for every behavior the change touches. When it
  finds none, the proposal says what was searched, so a reviewer can see a search that stopped
  early, as the one behind `2a60dcd7` did. `skip_specs` stays available for that case, as here.
- **Name a source a reader can open, in every revision.** A design names a tracked file, a commit, a
  CI run or the command that produced the figure, and quotes the result, not the log; execution
  logs stay with their owners, as the existing design rule requires. The rule covers revisions
  because the defect in `814743d5` was written in one.

## Risks / Trade-offs

- [A writer names a search without doing it] → Review still reads the specifications; the rule
  makes a search's scope visible rather than proving it complete.
- [Writing a proposal or design takes one more step] → The case in the proposal cost a review round
  and two corrections (`build/evidence/declare-the-external-links-gate/review-answers.md` in the
  main checkout); the added step is a search and a re-read.
