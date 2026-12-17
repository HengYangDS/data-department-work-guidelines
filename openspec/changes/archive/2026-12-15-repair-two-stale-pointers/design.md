# Design: repair-two-stale-pointers

## Context

The two pointers and the audit that found them are stated in the proposal. This file records what
the fix chooses between.

## Goals / Non-Goals

- Goals: every pointer in the guidance leads somewhere its reader can follow, and the release's
  live link check covers the one pointer into another repository.
- Non-Goals: no restatement of the ETHOS record form here, no change to any requirement, any
  topic page, the Changelog's released sections, or the `external-links` gate's place in the proof
  sets.

## Decisions

- The record form's link names the locked ETHOS release's tag, 0.2.0-beta.15, not the product's
  moving branch: the sentence says "installed ETHOS", and the tag selects the tree that
  `.config/mise/config.toml` already locks. A branch URL would describe whichever form the product
  holds later, which is not the one this repository runs against.
- The delegation to ETHOS stays; the form is not restated here. The form has one owner, and a
  topic states a rule it does not own only by linking to it (DR-0007). A restated field list would
  be a second statement that no check reconciles with ETHOS's.
- The example tag becomes `v11.0.0` rather than being removed: the public entry's requirement asks
  it to tell readers to name a signed release tag, and an example is how that instruction shows its
  shape.

## Risks / Trade-offs

- The tag URL names one release, so a later ETHOS rebind must update it -> the Change that moves
  the lock carries that edit, and CONTRIBUTING already asks it to run `external-links` then.
- Reading the form now needs the network -> the record's own sections and the status vocabulary in
  this repository's copy stay readable offline, and only the form's owning text is remote.
- A reader on a fork of ETHOS, or on the GitLab mirror, may not reach the GitHub host -> the
  repository publishes to GitHub first, and the link names the same product revision.

## Migration Plan

One commit applies both file changes; reverting it restores the old pointer and example.
