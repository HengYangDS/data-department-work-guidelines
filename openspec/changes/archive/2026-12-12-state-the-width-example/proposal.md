## Why

Step 4 of "Make a change" states the width rule and its carve-out (`CONTRIBUTING.md` lines 49–50,
landed in `3e08fc3f` on 2026-12-12): the repository's own text is wrapped within the width
`.editorconfig` declares, a line whose only long part is one literal keeps its width, and so does a
table row. It names the kinds and gives no instance, so a contributor holding a long line still
has to decide whether its long part is "one literal" — one phrase carries the whole judgement.
The page already holds such a line, the `ethos publish` command, and pointing at it costs one
sentence.

## What Changes

- Step 4 names an instance: the `ethos publish` command under "Publish a release" keeps its width,
  because it runs past it and splitting it would break a command a reader copies.
- One `Unreleased` Changelog entry records it.

Out of scope: an example of every kind, and any change to the rule or its wording.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. `openspec/specs` was searched on 2026-12-12 for width, wrap, literal,
example and column: no requirement governs line width, and none asks a page to illustrate a rule of
its own. `guidance-discovery`'s "Unique normative owner" is unaffected, because the example cites
lines the page already holds and states no second rule.

## Duties

- **Altered:** none. Contributing binds maintainers who change this repository; the added sentence
  states no duty of members or Agents.
- Judged against the text before the change and against every other rule on the same act in the
  [charter](../../../../docs/charter.md) and the topics: the [communication
  topic](../../../../docs/communicate.md)'s "Write for Fidelity, Clarity, and Elegance" owns how prose
  reads, and an example serves it rather than departing from it. These two are named as examples of
  the rules judged; none others bind the act.

## Impact

- `CONTRIBUTING.md` (step 4 of "Make a change") and `CHANGELOG.md`.
- Nothing reads the added sentence.
