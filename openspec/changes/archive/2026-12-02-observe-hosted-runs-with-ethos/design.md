# Design

## Context

See `proposal.md`.

## Goals / Non-Goals

**Goals:** Contributing names ETHOS's own reader for a Forge's runs, and a maintainer can tell a run
that no runner took from a run that failed.

**Non-Goals:** changing the CI platform, which the owner set to ARM macOS on 2026-11-25; an
automatic rerun, which belongs to ETHOS (request 14).

## Decisions

**D1. One reader for both Forges.** `ethos publish --observe-hosted` reads every CI peer and refuses
`--peer`. A maintainer who publishes one Forge at a time reads that Forge's own state in its result;
a peer not yet published shows `no_run` and does not stand for a failure of the other. It reads only
the checkout's head, so `--expect-head` binds it to the commit being delivered.

**D2. Rerun once, by hand.** A GitHub run cancelled with no runner and no step says nothing about
the head. Contributing says to rerun it once. The sentence goes when ETHOS reports the case itself
(request 14).

## Risks / Trade-offs

- [ETHOS changes the flag or its result] → the guide names the command, and the installed
  release's help is its owner; a later Change follows a renamed form.

## Migration Plan

None. Rollback: revert the Change.
