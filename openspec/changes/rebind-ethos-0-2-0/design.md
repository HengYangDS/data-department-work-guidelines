# Design

## Context

See [proposal.md](proposal.md). The pin is the GitHub entry in `.config/mise/config.toml`, so
this move touches one value and what `mise lock` derives from it. Read at `3c8f8290` on
2026-12-23:

- The installed release is 0.2.0-beta.18 (`ethos status --json` reports `0.2.0-beta.18`, source
  `75c0a7def`). 0.2.0 is not yet in the host's Mise store; `mise install` of
  `github:HengYangDS/ethos@0.2.0` refused under locked mode because the lock still describes
  0.2.0-beta.18, so the pin and the lock move before the install.
- `0.2.0`'s GitHub release was published at 05:15:52 UTC (13:15:52 local) with 14 assets, not a
  pre-release; the tag `v0.2.0` is the annotated tag `6273f463`, peeling to `4521849e`.
- At `v0.2.0`, `docs/governance/docs-registry.md` carries the heading `## Decision records`
  (read through the GitHub contents API), the anchor `docs/decisions/README.md` links.
- The authorizing rebuild record `remove-generated-line-from-history` declares
  `base = "569aad90"`; its re-anchor Change landed `dev` at `3c8f8290`.
- The Work Lane `work/20261223-rebind-ethos-0-2-0` starts on `3c8f8290`.

## Goals / Non-Goals

**Goals:**

- The locked supply installs ETHOS 0.2.0 on every declared platform, checking each archive
  against its release attestation.
- The written record names 0.2.0 as the release the repository runs.

**Non-Goals:**

- No Change to any guideline, specification, gate or declared command.
- No gap that a report names is repaired here; this Change only reads it.
- No publication, release or Lane retirement is a task of this Change.

## Decisions

### D1. Move the pin and lock it with native `mise lock`

`mise lock` re-resolves `"github:HengYangDS/ethos" = "0.2.0"` for the three declared platforms
with provenance `github-attestations`, and its checksums are compared with the release's
`SHA256SUMS` asset and each archive's published digest. `minimum_release_age = "24h"` is taken
to govern what Mise resolves from a range, an exact version naming one release and resolving
nothing; the same reading let the 0.2.0-beta.18 lock succeed under one hour after publication.
Rollback is the runtime the installed hook reports as its rollback (0.2.0-beta.18); reverting
the pin and running `ethos hook install` undoes a bad pin.

### D2. Converge the hook runtime to 0.2.0

`ethos hook install` converges the repository-family hook runtime through Git-common activation.
A plain run follows the accepted branch's pin, so until this Change lands on `dev` it keeps
0.2.0-beta.18; the lane selected 0.2.0 explicitly with `--runtime` (the installed mise 0.2.0
runtime) and `--reason`, which wrote the successor receipt
`.git/ethos/receipts/runtime-selection/0.2.0-beta.18.json`. `ethos status --json` on the lane
then reads 0.2.0.

### D3. No `[screen]` declaration

The beta.18 rebind read no `screen-output` and no `structured-logging` gap in this repository,
and 0.2.0 adds no new reporting obligation; a docs-only repository with no source file writing
to the screen needs no `[screen] modules` entry. The paradigm report on the lane head confirms
the reading.

### D4. Move the decision-record link with the tag

`docs/decisions/README.md` links installed ETHOS's section "Decision records" at
`v0.2.0-beta.18`; the heading is at `v0.2.0`, so the link moves with the installed release.

### D5. Read the paradigm reports and recheck the gate registry comment

The paradigm report on the lane head under 0.2.0 is read and recorded in `tasks.md`. The gate
registry's comment about the shipped `skills` gate is rechecked against installed 0.2.0 and
edited only if it no longer holds.

## Risks / Trade-offs

- [A fresh `mise install --locked` from the new lock is not yet observed in hosted CI] → this
  host installed 0.2.0 from it (tasks 1.2), and the lock checks all three targets' provenance
  and checksums against the release assets; hosted CI runs the locked release after publication.
- [0.2.0 was cut without a release candidate and without the adopter observation the
  distribution specification requires, under a waiver DR-0053 records] → the release lists what
  it does not qualify; a withdrawn release would leave the pin pointing at gone assets, and
  rollback is the runtime the installed hook reports (0.2.0-beta.18).
- [The authorizing rebuild record is bound at `3c8f8290`] → this landing advances `dev` outside
  the authorizing Change, so the record unbinds until the next Change re-anchors its `base` to
  the landed head (`remove-generated-line-from-history`).

## Migration Plan

The rollback reverts this Change and runs `ethos hook install` for the 0.2.0-beta.18 runtime.
The Change after it re-anchors the history rebuild record on the new `dev` head.
