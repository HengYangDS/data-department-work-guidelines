# Design

## Context

See [proposal.md](proposal.md). The pin is already the GitHub entry (`ethos-github-pin`), so this
move touches one value in `.config/mise/config.toml` and what `mise lock` derives from it. The
runtime selected into the Git common directory is 0.2.0-beta.16 since the identity repair
(`receipts/runtime-selection/0.2.0-beta.15.json`, 2026-12-17 12:18), with 0.2.0-beta.15 as the
rollback.

## Goals / Non-Goals

**Goals:**

- The locked supply installs ETHOS 0.2.0-beta.16 on every declared platform, checking each archive
  against its release attestation.
- The written record names 0.2.0-beta.16 as the release the repository runs.

**Non-Goals:**

- No Change to any guideline, specification, gate or declared command.
- No gap that a new reporting obligation reports is repaired here; this Change only reads it.
- No publication, edition or Lane retirement is a task of this Change.

## Decisions

**D1 — Bind the release about nine hours after it was published.** `minimum_release_age = "24h"`
governs what Mise resolves from a range; an exact version names one release and resolves nothing.
A trial `mise lock` in a copy outside the repository at 12:29 accepted 0.2.0-beta.16 with all three
platforms verified. The beta.15 bind took an earlier release about two hours old for the same
reason, and the department head asked that the repository move once the repair release appears.
Rollback is the 0.2.0-beta.15 runtime; a bad bind is one `hook install` away from undone.

**D2 — Keep the runtime selection the repair made.** `hook install` on this lane at 12:18 selected
runtime `d035d856…` (0.2.0-beta.16) with `fda39382…` (0.2.0-beta.15) as the rollback, in a
successor receipt for pin 0.2.0-beta.15. The pin this Change writes makes that selection the
accepted one; no second `hook install` runs.

**D3 — Move the decision-record link with the tag.** `docs/decisions/README.md` links installed
ETHOS's section "Decision records" at `v0.2.0-beta.15`. The section is at the same heading at
`v0.2.0-beta.16`, so the link moves with the installed release.

**D4 — Repair first, then bind.** The identity repair ran under 0.2.0-beta.16 while the pin still
named 0.2.0-beta.15 (`build/evidence/identity-repair-aa62305a/apply.json`). This Change therefore
starts from the repaired head `aabd73e7`, and both Forges receive one history.

## Risks / Trade-offs

- [A hosted install cannot verify the attestation anonymously] → The first hosted run of the
  GitHub-pin head on GitHub printed `GitHub artifact attestations verified` for 0.2.0-beta.15 in
  its install step (run 49977316853, 2026-12-17 12:39). GitLab's first install of 0.2.0-beta.16
  is observed after the publication.
- [The Linux entries are not installed here] → `mise lock` checked all three targets' provenance,
  and no job on this host installs Linux; their checksums equal the release's `SHA256SUMS` and
  each archive's published digest.
- [The release is a pre-release] → Its Changelog entry names the upgrade from 0.2.0-beta.15 and
  the repair this repository needed; a withdrawn release would leave the pin pointing at gone
  assets, and rollback is the 0.2.0-beta.15 runtime.

## Migration Plan

The rollback reverts this Change's commit and re-runs `hook install` for the 0.2.0-beta.15
runtime, which the selection still holds as its rollback.
