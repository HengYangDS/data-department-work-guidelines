# Design

## Context

See [proposal.md](proposal.md). The review note is
`build/evidence/fix-second-review-findings/review-3.md`. The two commits are `54afa58e`
(`fix-pending-guideline-faults`: README, `docs/README.md`, charter, communicate, data, decide,
deliver, human-agent) and `1f5e9d4e` (`fix-remaining-guideline-faults`: README, communicate,
data, deliver, human-agent).

## Goals / Non-Goals

**Goals:**

- Make each entry name only what its Change changed.

**Non-Goals:**

- Any other text edit and anything about `v11.6.0` or older entries.

## Decisions

### 1. Describe each Change by its own diff

The first entry names the eight pages of `54afa58e`; the second names the five pages of
`1f5e9d4e`.

## Risks / Trade-offs

- An entry with the wrong attribution could still omit an edit → each page list is taken from
  the commit's own `--stat` output.
