## Context

See proposal.md. `openspec/config.yaml` already holds the repository's rules for each artifact, and
`openspec instructions proposal --change <id> --json` returns them under `rules` to whoever writes
the artifact (checked on this Change). A rule placed there therefore reaches every writer, person
or Agent, at the moment of writing, without a second document.

## Goals / Non-Goals

**Goals:**

- A proposal says which current requirements it contradicts or narrows before review, not after.
- A design's figures come from their sources, named.

**Non-Goals:**

- A check that enforces either rule: the OpenSpec gate validates structure, not whether a search
  was thorough; review still judges that.
- Rewriting archived Changes.

## Decisions

- **Put the rules in the OpenSpec configuration.** It is the native owner of artifact rules, and
  OpenSpec delivers it with each artifact's instructions. Rejected: a paragraph in `CONTRIBUTING.md`
  or `openspec/README.md`, which a writer reads only by choice; a memory or habit of one session,
  which does not reach another writer.
- **Name the search, not a list.** The proposal rule asks for a search of the specifications for
  every behavior the change touches, because no fixed list of requirements can know a future
  change. The no-spec marker stays available when the search finds nothing, as here.
- **Name a source a reader can open.** A design names a tracked file, a commit, a CI run or the
  command that produced the figure. Execution logs stay with their owners, as the existing design
  rule requires; the design gives only the reference.

## Risks / Trade-offs

- [A writer names a search without doing it] → Review still reads the specifications; the rule
  makes an omission visible as a missing name rather than preventing it.
- [Writing a proposal takes one more step] → A search of `openspec/specs` takes seconds; each case
  in the proposal cost a review round.
