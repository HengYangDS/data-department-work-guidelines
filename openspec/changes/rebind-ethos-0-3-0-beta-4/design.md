# Design

## Context

See [proposal.md](proposal.md). The previous rebind was
`openspec/changes/archive/2026-12-28-rebind-ethos-0-3-0-beta-3`.

## Goals / Non-Goals

**Goals:**

- Declare and lock ETHOS 0.3.0-beta.4, and let the native projections of this release replace
  the old ones.

**Non-Goals:**

- Any change to guidelines content, gates or contributor commands beyond what the release
  requires.

## Decisions

### 1. Native tools only

`mise lock` writes the lockfile; `ethos hook install` selects the runtime; `ethos lane
project --apply` writes a drifted generated workflow. No hand edit of the lockfile or
workflow.

## Risks / Trade-offs

- The beta.4 CI model pins `jdx/mise-action` v5.8.0 → the projection drift check reports the
  workflow and the lane project command rewrites it.
