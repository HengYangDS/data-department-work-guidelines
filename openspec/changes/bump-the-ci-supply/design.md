## Context

`CONTRIBUTING.md` says installed ETHOS generates both Forges' CI files from
`.config/ci/verification.toml` and that `mise run check` refuses drift. The workflow's `version:`
line therefore follows `[supply] mise_version`, which stood at `2026.11.14`. A rebind to a new ETHOS
release has moved it before (12-05, with the `jdx/mise-action` pin); this is the same single source,
moved by the owner's 12-08 instruction rather than by a product release.

Two facts measured at 06:15–06:23 CST decide the target:

- `jdx/mise` `v2026.12.5` was published 2026-12-07T11:23Z, less than 24 hours before this run;
  `v2026.12.4` was published 2026-12-06T11:05Z and is eligible. The repository already declares
  `minimum_release_age = "24h"`, which is the owner's cooldown stated in the supply itself.
- The three pinned Actions: `actions/checkout` and `actions/upload-artifact` are at their newest
  eligible releases; `jdx/mise-action@924e7c58` (v5.3.0) is behind v5.5.0, and that pin is written in
  ETHOS's own model (`resources/.config/ci/verification.cue:62`). A local change to it would be
  projection drift from the bound runtime and would be refused by `ethos lane project --check`.

A pre-flight on an isolated copy: the official `mise-v2026.12.4-macos-arm64` asset, its `SHASUMS256`
entry verified, run with an isolated data directory, read this repository's config and installed the
locked `http:ethos@0.2.0-beta.13` (19.7 s); `ethos --version` then printed `0.2.0-beta.13`. The
release notes of 2026.12.0 to 12.4 name one breaking change — removal of already-deprecated config
forms — and this repository's config uses none of them; the pre-flight is the evidence.

## Goals / Non-Goals

**Goals:**

- The hosted CI installs the newest stable Mise that is at least 24 hours old.
- The generated CI files follow from the declaration, with no hand edit and no projection drift.

**Non-Goals:**

- Not moving the `jdx/mise-action` pin: it belongs to ETHOS's model. It is reported, not changed.
- Not moving `http:ethos`: that is a product release, not the supply instruction.
- Not adding an automated bump: the owner's instruction is a decision to act on, not a job to
  schedule.

## Decisions

1. **2026.12.4 now, not 2026.12.5.** The cooldown is the repository's own setting; 12.5 is eligible
   after 2026-12-08T11:23Z and can ride the next change without a special step.
2. **Change the declaration, regenerate the projection.** Editing the generated workflow by hand
   would fail the projection check and break the one-source rule.
3. **Record the action pin as a finding instead of bumping it.** Its owner is ETHOS's model; a local
   patch is the vendor-modification case the shared rules forbid.

## Risks / Trade-offs

- **A Mise 12.x breaking change reaching CI.** The one named change touches config forms this
  repository does not use, and the pre-flight proved the config parses and installs under 12.4.
  If CI fails anyway, reverting the one line is a bounded rollback.
- **The action stays behind until ETHOS moves it.** v5.3.0 to v5.5.0 is two minors inside one major;
  the risk of staying is low and the fix is ETHOS's to schedule.

## Migration Plan

Land on `dev` and publish; the next CI run uses 2026.12.4 and the paired ETHOS release is untouched.
Rollback: set `mise_version` back to `2026.11.14` and regenerate.
