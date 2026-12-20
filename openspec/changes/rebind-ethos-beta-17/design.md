# Design

## Context

See [proposal.md](proposal.md). The pin is already the GitHub entry (`ethos-github-pin`), so this
move touches one value in `.config/mise/config.toml` and what `mise lock` derives from it. The
runtime selected into the Git common directory is 0.2.0-beta.17 (runtime digest `4766c8b3…`): the
successor receipt `.git/ethos/receipts/runtime-selection/0.2.0-beta.16.json` names it for pin
0.2.0-beta.16, and the installed hook reports runtime `d035d856…` (0.2.0-beta.16) as its rollback
(`lane-status-after-pin.json`, `data.hook_runtime.rollback.runtime`).

The Work Lane `work/20261220-rebind-ethos-beta-17`, minted under 0.2.0-beta.16, is not used: its
lease has no holder binding row and its holder spelling is the pre-beta.17 one, so 0.2.0-beta.17
refuses every mutation on it (`lease_binding_missing`, `lease_holder_mismatch`). It holds zero own
commits and the tree of `ddb26fae`. This Change is written on the fresh Work Lane
`work/20261220-rebind-ethos-beta-17-b`, started under 0.2.0-beta.17 at 00:34:37 on `ddb26fae`; the
old lane waits for the department head's decision on a lease takeover.

## Goals / Non-Goals

**Goals:**

- The locked supply installs ETHOS 0.2.0-beta.17 on every declared platform, checking each archive
  against its release attestation.
- The written record names 0.2.0-beta.17 as the release the repository runs.

**Non-Goals:**

- No Change to any guideline, specification, gate or declared command.
- No gap that a new reporting obligation reports is repaired here; this Change only reads it.
- No publication, release or Lane retirement is a task of this Change.

## Decisions

**D1 — Bind the release about two and a half hours after it was published.** I take
`minimum_release_age = "24h"` to govern what Mise resolves from a range, an exact version naming
one release and resolving nothing; that is reasoning, and the evidence is that native `mise lock`
succeeded 2 h 27 min after publication (22:22:14 release; `mise-lock.out` written 00:49:24). If
lock refuses, the bind waits. The change of the runtime to 0.2.0-beta.17 was already selected for
the repair (D2). Rollback is the runtime the installed hook reports as its rollback (`d035d856…`,
0.2.0-beta.16); a bad pin is one `hook install` away from undone.

**D2 — Accept the runtime selection the repair made.** `hook install` on the repair lane selected
runtime `4766c8b3…` (0.2.0-beta.17) in a successor receipt for pin 0.2.0-beta.16, with the reason
"Repair aa62305a's empty recorded email with 0.2.0-beta.17, then rebind the accepted pin in Change
`rebind-ethos-beta-17`". The pin this Change writes makes that selection the accepted one; no second
`hook install` runs.

**D3 — Move the decision-record link with the tag.** `docs/decisions/README.md` links installed
ETHOS's section "Decision records" at `v0.2.0-beta.16`. The heading `## Decision records` is at
`v0.2.0-beta.17` in `docs/governance/docs-registry.md` (read through the GitHub contents API), so
the link moves with the installed release.

**D4 — Repair first, then bind.** The identity repair ran under 0.2.0-beta.17 while the pin still
named 0.2.0-beta.16 (`build/evidence/identity-repair-3fa3b9c4/apply.json`). This Change therefore
starts from the repaired head `ddb26fae`, which `dev`, `candidate/dev` and `main` share, and both
Forges received that one history on `dev`.

**D5 — Read the new paradigm reports, repair none; keep the gate registry comment.** The three
obligations 0.2.0-beta.17 adds report and change no verdict, so their gaps are read on the lane head
and recorded in `tasks.md`. The gate registry's comment that the shipped `skills` gate declares no
required paths is still true at 0.2.0-beta.17: the packaged `gates.toml` declares no
`required_for_paths` for it, and the starter `assistant-surfaces` rule still asks for it under
`.agents/skills/**`. The comment stays; `system/gates.toml` is not edited.

## Risks / Trade-offs

- [The GitLab pipeline of the repaired head did not run] → GitLab runner 108 is offline since
  2026-12-19 06:02:17 UTC; the `dev` publish applied at 00:01:17 on 2026-12-21, its pipeline 25346
  waited pending, and the host ticket was withdrawn at 00:31:01 with job 105417 cancelled. The
  hosted GitLab result for `ddb26fae`, and for this Change's head, is read when a runner is back.
- [A hosted install cannot verify the attestation anonymously] → The first hosted run of the
  GitHub-pin head on GitHub printed `GitHub artifact attestations verified` for 0.2.0-beta.15
  (run 49977316853). The first install of 0.2.0-beta.17 on each Forge is observed after the
  publication.
- [The Linux entries are not installed here] → `mise lock` checks all three targets' provenance, and
  no job on this host installs Linux; their checksums equal the release's `SHA256SUMS` and each
  archive's published digest.
- [The release is a pre-release] → Its Changelog entry names the upgrade from 0.2.0-beta.16 and the
  lease-binding change; a withdrawn release would leave the pin pointing at gone assets, and
  rollback is the runtime the installed hook reports (`d035d856…`, 0.2.0-beta.16).

## Migration Plan

The rollback reverts this Change and re-runs `hook install` for the 0.2.0-beta.16 runtime, which the
installed hook reports as its rollback.
