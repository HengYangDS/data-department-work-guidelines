# Proposal

## Why

Twice in two days a rule rewritten in its own place lost part of what it said, and only an
independent review caught it. `observe-hosted-runs-with-ethos` rewrote the sentence of Contributing
"Observe that Forge's ref and source jobs before calling it delivered" (`CONTRIBUTING.md` at
`2be38500`, line 96) and dropped the ref; its review called that blocking.
`wait-for-the-published-refs-run` rewrote the same paragraph and dropped "Read again while a run is
still going" (`CONTRIBUTING.md` at `7ca9063d`, line 100); its review asked for it back. Both reviews
are answered in the maintainer's local evidence (`build/evidence/observe-hosted/review-answers.md`
finding 1, `build/evidence/published-ref-run/review-answers.md` finding 4).

The rule that should have prevented it covers only a rule moved or restated from another file, and
it is stated twice, in words that already differ: step 5 of "Make a change" in Contributing says
that "a rule moved between files starts from its source sentence" (`CONTRIBUTING.md` at `d7798b53`,
line 62), and the shared context of `openspec/config.yaml` says that "A rule moved or restated from
another file starts from its source sentence and changes only what its new place requires"
(`openspec/config.yaml` at `d7798b53`, lines 11 to 13). `make-contributing-the-maintainer-entry`
added both, the second so that every artifact's instructions carry it (its `design.md`, lines 155 to
158).

## What Changes

- Step 4 of "Make a change", which governs every edit, states the rule once and covers a rule
  rewritten in place: the new text starts from the source sentence and keeps each of that sentence's
  actors, conditions, responsibilities, and limits, as communication asks of any text, changing only
  what its new place requires or what its Change's proposal names.
- Step 5 drops its moved-rule clause; the shared context of `openspec/config.yaml` keeps the rule
  only by pointing to the Edit step.
- The `Unreleased` entry that recorded both clauses is corrected. Step 4 and that entry are wrapped
  again at the 100 columns that `.editorconfig` declares.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. Searched `openspec/specs` on 2026-12-03 for restate, source sentence,
moved, rewrite and Contributing: guidance-discovery's "Unique normative owner" asks that each
current general obligation have one editable owner and that no second live paragraph be kept in step
with it; this change makes the moved-rule clause meet it, and changes no requirement.

## Duties

- **Altered:** none; Contributing binds maintainers, not members' work.

## Impact

- `CONTRIBUTING.md`, `openspec/config.yaml`, `CHANGELOG.md`.
- The other lines of `CONTRIBUTING.md` and `CHANGELOG.md` wider than 100 columns are left for their
  own change.
