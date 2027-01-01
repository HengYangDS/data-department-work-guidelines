# Design

## Context

See `proposal.md` — Why. The findings come from a read-only review of the diff of
`apply-followup-findings` (`45caadd8`), `record-replies-and-prose` (`f798caf9`) and
`per-peer-proposal-retire` (`ee272a6a`) against the current text at `d6d1fd05`. The ETHOS
states were checked in the installed 0.3.0-beta.3:
`ethos/application/publication/hosted.py` maps `unacquired` to `hosted_run_unacquired` and
lists `hosted_run_unacquired` in `OPEN_HOSTED_GAPS`; `hosted_runs.py` orders the peer states
`failed`, `unacquired`, `running`, `passed`.

## Goals / Non-Goals

**Goals:**

- Every edited statement matches the installed ETHOS and the current text.

**Non-Goals:**

- Changing ETHOS or the `skills` gate.
- Touching the GitLab delivery that is still owed.

## Decisions

### 1. Name the state, not the gap alone

The guide names the state the observation shows (`unacquired`) and the gap it carries
(`hosted_run_unacquired`), and adds `unacquired` to the list of peer states beside `no_run`
and `unknown`. The rerun instruction (`gh run rerun RUN_ID`) stays.

### 2. The exit names every pointer it removes

Request 25's exit lists the field, the README digest step and the `CONTRIBUTING.md` pointer
so carrying the exit out leaves no sentence pointing at a removed step.

## Risks / Trade-offs

- The Changelog's `Unreleased` section is not yet in a release, so its wording is corrected in
  place, as the contributor guide asks of an earlier `Unreleased` entry.
