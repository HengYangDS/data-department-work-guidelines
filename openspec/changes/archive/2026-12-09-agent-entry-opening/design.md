## Context

See [proposal.md](proposal.md). The paragraph is a declaration of installed ETHOS; the paradigm
compares an entry's opening with it word for word, ignoring only how whitespace wraps.

## Goals / Non-Goals

**Goals:**

- The paradigm report under 0.2.0-beta.14 names no `agents-entry` gap for this repository.
- The entry still leads Data Department work to the task map at the release a project names, and
  maintainers to Contributing.

**Non-Goals:**

- Changing what an Agent must do to change the repository: the steps in Contributing stay as they
  are.
- Adding a section heading to widen the opening. A heading only to move the checker's boundary would
  give the short entry a structure its content does not need.

## Decisions

- **The declared paragraph comes first.** The entry has no section heading, so its opening is its
  first paragraph; the paragraph must be that paragraph. Alternative considered: keep the task-map
  pointer first and add a level-two heading after the declared paragraph; rejected as above.
- **The paragraph is copied, not composed.** Its text is the `agents_entry` value at
  `v0.2.0-beta.14`, wrapped at the entry's existing line width. A later release that changes the
  declaration reports the entry again, and the rebind that takes that release updates it.
- **The entry's own sentence keeps only what the paragraph does not say.** "Run `ethos status
  --json` from the intended worktree, follow its result" is in the declared paragraph; the pointer
  to Contributing is not, and stays.
- **The earlier `Unreleased` entry changes instead of a second one.** It describes the entry of the
  edition in preparation, which this Change alters.

## Risks / Trade-offs

- [An Agent doing Data Department work reads the ETHOS paragraph first] → Its first sentences bind
  whoever changes this repository, not a reader of the guidelines, who needs nothing installed; the
  task-map pointer follows it in the same short file.
- [The declaration changes in a later release] → The paradigm reports the entry again, so the drift
  is visible, not silent.

## Migration Plan

Edit, check the paradigm report locally, run the repository's check and the full proof, then
propose, read both Forges' runs, land and publish `dev`. To roll back, restore the earlier entry in
a new Change; the obligation then reports again and blocks nothing.
