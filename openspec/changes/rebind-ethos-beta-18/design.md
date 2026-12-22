# Design

## Context

See [proposal.md](proposal.md). The pin is the GitHub entry in `.config/mise/config.toml`, so this
move touches one value and what `mise lock` derives from it. Read at `6a4f77ff` on 2026-12-22:

- The installed release is 0.2.0-beta.17 (`ethos status --json` reports `0.2.0-beta.17`, source
  `695fb13d…`); `0.2.0-beta.18` is installed in the host's Mise store as well.
- `0.2.0-beta.18`'s GitHub release was published at 13:51:32 UTC (21:51:32 local) with 14 assets;
  the tag `v0.2.0-beta.18` is `a1512bc5`, peeling to `75c0a7def`.
- The repository holds no source file that writes to standard output or to standard error: the
  R-65 fleet scan at this `dev` with ETHOS dev `31e7b19eb` reports 0 `screen-output` and 0
  `structured-logging` gaps, so `.ethos/profile.toml` gets no `[screen]` declaration.
- At `v0.2.0-beta.18`, `docs/governance/docs-registry.md` carries the heading `## Decision records`
  (read through the GitHub contents API), the anchor `docs/decisions/README.md` links.
- The Work Lane `work/20261222-rebind-ethos-beta-18` starts on `6a4f77ff`.

## Goals / Non-Goals

**Goals:**

- The locked supply installs ETHOS 0.2.0-beta.18 on every declared platform, checking each archive
  against its release attestation.
- The written record names 0.2.0-beta.18 as the release the repository runs.

**Non-Goals:**

- No Change to any guideline, specification, gate or declared command.
- No gap that a new reporting obligation reports is repaired here; this Change only reads it.
- No publication, release or Lane retirement is a task of this Change.

## Decisions

### D1. Move the pin and lock it with native `mise lock`

`mise lock` re-resolves `"github:HengYangDS/ethos" = "0.2.0-beta.18"` for the three declared
platforms with provenance `github-attestations`, and its checksums are compared with the release's
`SHA256SUMS` asset and each archive's published digest. `minimum_release_age = "24h"` is taken to
govern what Mise resolves from a range, an exact version naming one release and resolving nothing;
native `mise lock` succeeded about 1 h 5 min after publication (21:51:32 local; `mise-lock.out`).
Rollback is the runtime the installed hook reports as its rollback (0.2.0-beta.17); reverting the
pin and running `ethos hook install` undoes a bad pin.

### D2. Converge the hook runtime to 0.2.0-beta.18

`ethos hook install` converges the repository-family hook runtime through Git-common activation;
after the pin moves, it activates the installed 0.2.0-beta.18 runtime for this repository, and
`ethos status --json` on the lane reads it.

### D3. No `[screen]` declaration

The R-65 fleet scan at `6a4f77ff` reports no `screen-output` and no `structured-logging` gap in
this repository; a docs-only repository with no source file writing to the screen needs no
`[screen] modules` entry.

### D4. Move the decision-record link with the tag

`docs/decisions/README.md` links installed ETHOS's section "Decision records" at
`v0.2.0-beta.17`; the heading is at `v0.2.0-beta.18`, so the link moves with the installed release.

### D5. Read the new paradigm reports and recheck the gate registry comment

The two obligations 0.2.0-beta.18 adds report and change no verdict, so their gaps are read on the
lane head and recorded in `tasks.md`. The gate registry's comment about the shipped `skills` gate is
rechecked against installed 0.2.0-beta.18 and edited only if it no longer holds.

## Risks / Trade-offs

- [A fresh `mise install --locked` from the new lock is not yet observed on this host or in
  hosted CI] → the lock checks all three targets' provenance and checksums against the release
  assets; hosted CI runs the locked release after publication.
- [The release is a pre-release] → its Changelog entry names the upgrades; a withdrawn release
  would leave the pin pointing at gone assets, and rollback is the runtime the installed hook
  reports (0.2.0-beta.17).
- [The authorizing rebuild record is bound at `6a4f77ff`] → this landing advances `dev` outside
  the authorizing Change, so the record unbinds until the next Change re-anchors its `base` to the
  landed head (`remove-generated-line-from-history`).

## Migration Plan

The rollback reverts this Change and runs `ethos hook install` for the 0.2.0-beta.17 runtime. The
Change after it re-anchors the history rebuild record on the new `dev` head.
