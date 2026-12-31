# Design

## Context

See `proposal.md` — Why. Evidence for the three gaps is in
`build/evidence/cut-release-11-4-0-edition/` (GitHub refusals `pub-gh-apply.json`,
`pub-gh-dev-apply.json`; the readiness refusal `archive-apply.json`; the observation and
retirement retries `observe-hosted.json`, `retire-proposal-preview.json`) and in
`build/evidence/retrospectives/2026-12-31.md`.

## Goals / Non-Goals

**Goals:**

- Each of the three procedure texts names its precondition in the place a maintainer reads
  before acting.

**Non-Goals:**

- Changing any specification requirement or the release workflow itself.
- Additions to `docs/governance/` topics; these are procedure notes, not duties.

## Decisions

### 1. Precondition in the step that hits it

The GitHub refusal happens when the accepted and release branches are published in step 3 of the
release guide; the sentence sits at that step. The link depth is an OpenSpec artifact rule and
sits in `openspec/config.yaml`'s proposal rules. The retry sits at the observation and retirement
steps that returned `unknown`.

### 2. Repository root is three levels up before archive

A Change's files live in `openspec/changes/<id>/`; the archive adds `archive/<date>-<id>/` and
rewrites the links one level deeper, so the pre-archive link to the repository root is
`../../../`.

## Risks / Trade-offs

- The GitHub sentence names `GH006`; if GitHub changes the message text, the sentence still
  describes the condition and the code is illustrative.
