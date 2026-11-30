## Context

See proposal.md. `openspec/config.yaml` holds a shared `context` and the repository's rules for
each artifact. `openspec instructions <artifact> --change <id> --json` returns the context with
every artifact and each artifact's own rules under `rules` (run on this Change for all four
artifacts). A statement placed there therefore reaches every writer, person or Agent, at the moment
of writing, without a second document.

## Goals / Non-Goals

**Goals:**

- A proposal says which current requirements it contradicts or narrows, and what it searched,
  before review rather than after.
- Every artifact's figures and accounts of other Changes or runs come from their sources, named, in
  every revision.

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
- **State the re-read once, for every artifact.** The second defect sat in a design and its repeat
  in a proposal, so the statement goes in the shared context rather than in one artifact's rules,
  where it would have to be copied. It names a source a reader can open (a tracked path, a commit,
  a CI run or a command), and quotes the result, not the log; execution logs stay with their owners,
  as the existing design rule requires. It covers revisions because the defect corrected in
  `814743d5` was written in `42a49c96`, a revision. It applies to reported facts only: a count that
  a requirement sets, such as a number of pieces of evidence, is a rule with no source to read, and
  the specs rule keeps implementation names out of requirements.

## Risks / Trade-offs

- [A writer names a search without doing it] → Review still reads the specifications; the rule
  makes a search's scope visible rather than proving it complete.
- [Writing an artifact takes one more step] → The case in the proposal cost a review round and two
  corrections (`42a49c96`, `814743d5`); the added step is a search and a re-read.
