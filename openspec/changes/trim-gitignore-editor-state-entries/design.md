# Design: trim-gitignore-editor-state-entries

## Context

Root-directory file review on 2026-12-15 found two personal-tool entries in `.gitignore`.

## Decision

`.ethos/state/` stays (runtime state of a tracked directory).
`.idea/` and `.serena/` are removed (personal editor and indexer state).
`.DS_Store` stays (macOS metadata any contributor on this platform produces).

## Risks

Contributors relying on repository-level ignore for these paths must add them to their own global
ignore file. No build or CI impact.

## Rollback

Re-add the two lines in a follow-up Change.
