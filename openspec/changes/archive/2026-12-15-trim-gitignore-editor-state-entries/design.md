# Design: trim-gitignore-editor-state-entries

## Context

A root-directory review on 2026-12-15 found `.gitignore` listing `.idea/` and `.serena/`, the
state of one contributor's editor and indexer, and `.gitattributes` declaring
`* text=auto eol=lf` with no binary overrides. See the proposal for why both gaps matter.

## Goals / Non-Goals

- Goals: the repository's ignore contract covers only output every contributor produces, and
  `.gitattributes` names the binary types it must never convert.
- Non-Goals: no change to `.editorconfig`, the repository's declared wrap width, any guideline
  page, or any specification requirement. The review found all 273 git-tracked files with
  correct final newlines and `ethos lane format` preview reporting zero drift, so no
  format-only commit belongs here.

## Decisions

- `.gitignore` drops `.idea/` and `.serena/` and retains `build/`, `.ethos/state/` and
  `.DS_Store`: repository-generated output, runtime state of a tracked directory, and Finder
  metadata this platform's contributors produce. Personal tool state moves to each
  contributor's global ignore file rather than a longer repository list, because the ignore
  file is a shared contract, not a per-tool registry.
- `.gitattributes` keeps `* text=auto eol=lf` and adds explicit `binary` declarations for
  common image, font and archive types. An override list beats removing the global rule: the
  rule keeps text normalization uniform, while the list closes the corruption gap for binary
  blobs before one is committed.

## Risks / Trade-offs

- A contributor who relied on repository-level ignore for `.idea/` or `.serena/` must add the
  entry to their own global ignore file → the Changelog entry names the moved responsibility.
- An unlisted binary type could still be converted → the list covers the types this
  repository plausibly receives; extending it is a one-line follow-up.

## Migration Plan

One commit applies both file changes; rollback is reverting it.
