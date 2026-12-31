# Design

## Context

See `proposal.md` — Why. ETHOS's reply was relayed by the ETHOS 纳管回流 session on 2026-12-31
14:42; the `architecture-publications` receipt arrived at 14:43. Both are in the untracked
request log `build/evidence/expert-committee-20261201-repo/ethos-requests.md`. The humanizer
findings are in the runbook entry of 2026-12-31 22:45 (a read-only review of the lane head).

## Goals / Non-Goals

**Goals:**

- The request register shows Requests 25–27 as answered, with the local hold each waits on and
  the exit that removes it.
- The consumer register shows the latest observation of its one consumer.
- Three repeated clauses are gone with no rule changed.

**Non-Goals:**

- Dropping `expected_digest` from `package.toml`, setting `route_source` or `routes` in
  `activation.toml`, or removing the manual rerun step: all wait on the ETHOS release that
  ships requests 25–27.
- Rewording `docs/governance/grow.md`, whose flagged sentence carries the measure; the review
  called it optional and it was the earlier writing pass's own wording.

## Decisions

### 1. One row per answered request

Requests 25–27 follow the form of Requests 23 and 24: state `answered 2026-12-31`, the local
hold that stays until the ETHOS release ships, and the exit. Request 25 adds an explicit
prohibition to delete the field before ETHOS's new schema version, because the installed
schema refuses a manifest without it.

### 2. The consumer observation is the reply

`architecture-publications` reported moving its pin to `v11.5.0` (commit `b324a874`, dev and
main published, its own check on `v11.5.0` ok). The row records the tag and the date, as the
previous `v11.4.0` row did.

### 3. Restatements removed, duties kept

Each edit removes only the repeated clause or joins two sentences; the requirement, its
conditions and its owner remain. The charter, decision topic and runner guide are normative
text, so the proposal names that no duty changes.

## Risks / Trade-offs

- The request register is a snapshot; a later ETHOS release changes the exit conditions.
- The check gate for the governance pages compares prose, not meaning; the diff is small
  enough to read sentence by sentence.
