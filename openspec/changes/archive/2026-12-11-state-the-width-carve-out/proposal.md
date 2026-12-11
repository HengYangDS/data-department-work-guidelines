## Why

`.editorconfig` declares `max_line_length = 100` for every file, and Change
`wrap-the-wide-lines` (landed `7a98c1e2`, 2026-12-03) wrapped the repository's own prose to that
width. Its proposal and design D2 carve one kind out — a line whose only long part is one literal
command or one URL keeps its width — and keep the `check` task's and the Skill's description
strings at theirs. Tables they leave outside the count without stating a rule: the proposal counts
"45 lines outside fences, tables, `openspec/changes/archive/` and released Changelog sections".

Neither the carve-out nor its reason is stated anywhere in `CONTRIBUTING.md`; a search of the page
and the topics for width, wrap, column and line found no such statement on 2026-12-12. The same
question came up while that Change's rules were checked at `correct-the-release-steps`, and it took
a judgement call: `.editorconfig`'s `[*]` section reads as covering every file, while the wrapping
Change corrected only the files it named and kept literal commands at their width. A contributor
meets the same question whenever a command, a URL or a table row runs past the width, and the
answer should not have to be re-derived from two archived Changes.

## What Changes

- Step 4 of "Make a change" states the width rule and its carve-out: the repository's own text is
  wrapped within the width `.editorconfig` declares, and a line whose only long part is one literal
  — a URL, a literal command or a value — or a table row keeps its width, unchanged.
- One `Unreleased` Changelog entry records it.

Out of scope: every line that exceeds the width today; they already do so under the rule this
Change states, and the Change alters none of them. Also out of scope: a check that holds the
width, which the wrapping Change declined, and any change to `.editorconfig` itself.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. `openspec/specs` was searched on 2026-12-12 for width, wrap, column,
line, literal, table and format: no requirement governs line width or layout. `guidance-discovery`'s
"Unique normative owner" requires one editable owner for each general obligation and forbids a
second live paragraph kept in step with it; this Change gives the carve-out the owner it lacked,
and contradicts no requirement.

## Duties

- **Altered:** none. Contributing binds maintainers who change this repository, as the same step's
  other sentences do; it states no duty of members or Agents, and no topic section owns layout.
- Judged against the text before the change and against every other rule on the same act in the
  [charter](../../../../docs/charter.md) and the topics: the [communication
  topic](../../../../docs/communicate.md)'s "Write for Fidelity, Clarity, and Elegance" owns how
  prose reads, not its column width, and names no width; "Guideline Stewardship" in the charter
  decides who may change a guideline, not how a page is laid out. These two are named as examples
  of the rules judged; none others bind the act. Neither is restated here.

## Impact

- `CONTRIBUTING.md` (step 4 of "Make a change") and `CHANGELOG.md`.
- No page, gate or tool reads the added sentence: `.editorconfig` stays the width's only value,
  `wrap-the-wide-lines`'s archived Changes stay its history, and no check changes.
