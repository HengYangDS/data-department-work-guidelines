# Proposal: trim-gitignore-editor-state-entries

## Why

A root-directory review on 2026-12-15 found two housekeeping gaps:

1. `.gitignore` lists `.idea/` and `.serena/`, which are one contributor's editor and indexer
   state, not repository-generated output or a shared contract. Personal tool residue belongs in
   each contributor's global ignore file; the repository `.gitignore` should cover only output
   every contributor produces regardless of their tools.
2. `.gitattributes` sets `* text=auto eol=lf` without binary overrides. Any binary blob committed
   later (image, PDF) would be subjected to LF conversion; declaring known binary types now closes
   the gap before it matters.

The same review confirmed that all 273 git-tracked files have correct final newlines and
`ethos lane format` preview reports zero drift; no format-only commit is needed.

## What Changes

- `.gitignore` drops `.idea/` and `.serena/` and retains `build/`, `.ethos/state/` and `.DS_Store`.
- `.gitattributes` retains `* text=auto eol=lf` and adds explicit `binary` declarations for
  common binary types this repository or its contributors may encounter.
- `CHANGELOG.md` records both changes.
- No other tracked file changes.

## Capabilities

### New Capabilities

None. No new specification is introduced (`skip_specs: true`).

### Modified Capabilities

None. No existing specification requirement changes (`skip_specs: true`).

## Work duties

None. No rule on the same act changes.

## Impact

Contributors using JetBrains IDEs or the serena indexer must add their own tool state to their
personal global ignore file. Binary files committed under `.gitattributes`'s widened policy will
no longer risk LF-conversion corruption.
