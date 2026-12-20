# Proposal: drop-unused-gitattributes-binary

## Why

Change `trim-gitignore-editor-state-entries` (2026-12-15, commit `c838107a`) added twelve `binary`
overrides to `.gitattributes` for binary types "this repository or its contributors may
encounter". A read-only audit of the repository on 2026-12-20 found no tracked file of any of
those types (`git ls-files` lists no file of those types), so the twelve rules have never matched
a file. The repository holds only text files (Markdown, YAML, TOML, CUE, a lock file and a few
plain-text configuration files); a type that is never committed needs no override.

## What Changes

- `.gitattributes` keeps only `* text=auto eol=lf`; the comment and the twelve `binary` lines are
  removed.
- `CHANGELOG.md` records the removal under `Unreleased > Changed`.
- No other tracked file changes.

## Capabilities

### New Capabilities

None. No specification is introduced (`skip_specs: true`).

### Modified Capabilities

None. `openspec/specs` was searched on 2026-12-20: `guidance-discovery`, `publication` and
`verification` hold the repository's stored requirements, and none of them mentions
`.gitattributes` or binary file handling. No requirement is contradicted or narrowed.

## Work duties

None. The Change removes configuration that matches no tracked file and alters no duty of a
member or an Agent. Searched `docs/` for any statement about `.gitattributes` or binary file
handling and found none, so the charter and its topics state no rule on this file. Rules these
edits act under are [Make a change](../../../../CONTRIBUTING.md#make-a-change) step 4 (English and
the declared wrap width) and step 5 (`Unreleased` Changelog entries), and the Changelog's Keep a
Changelog form; they are obeyed and not restated. Other rules on the same acts, named as
examples, are Make a change steps 1–3 (the Work Lane, prewrite admission and `openspec new
change`) and the `openspec/config.yaml` rules for a Change's artifacts.

## Impact

`.gitattributes` shrinks to its one line. If a contributor commits a binary type later, the
contributor adds a `binary` line for that type in the same Change, as the file's previous text
intended.

Compatibility: no breaking change for the tracked tree. No current tracked file changes
behavior and no specification or generated file changes; the twelve rules and their comment leave
`.gitattributes` (15 lines to 1), and `CHANGELOG.md` gains one entry.
