# Proposal: drop-unused-gitattributes-binary

## Why

Change `trim-gitignore-editor-state-entries` (2026-12-15) added twelve `binary` overrides to
`.gitattributes` for image, font, archive and PDF types the repository might receive later. A
read-only audit of the repository on 2026-12-20 found no tracked file of any of those types
(`git ls-files` matched none), so the thirteen lines have never applied to a file and every reader
of the file reads them for nothing. The repository holds only Markdown, TOML, YAML, CUE, text and
a lock file; a type that is never committed needs no override.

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

None. The Change removes configuration that applies to no file and alters no duty of a member or
an Agent. The charter and the topics state no rule on `.gitattributes`. The rules these edits act
under are [Make a change](../../../../CONTRIBUTING.md#make-a-change) step 4 (wrapping and the
edited file's meaning) and step 5 (`Unreleased` Changelog entries), and the Changelog's Keep a
Changelog form; they are obeyed and not restated. No other rule binds the same acts.

## Impact

`.gitattributes` shrinks to its one line. If a binary type is committed later, its contributor
adds a `binary` line for that type in the same Change, as the file's previous text intended.

Compatibility: no breaking change. No behavior, specification or generated file changes; only
one configuration line's removal and a Changelog entry.
