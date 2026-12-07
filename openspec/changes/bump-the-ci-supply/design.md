## Context

`CONTRIBUTING.md` says installed ETHOS generates both Forges' CI files from
`.config/ci/verification.toml` and that `mise run check` refuses drift, so the workflow's `version:`
line follows `[supply] mise_version`, which stood at `2026.11.14`. The 12-05 rebind (`c2f2add7`)
regenerated that workflow but moved only its `jdx/mise-action` pin, which comes from installed
ETHOS's model; this Change moves `[supply] mise_version` in the declaration and regenerates from it.

Two facts decide the target, and the proposal carries the releases and their ages: `2026.12.5` is
younger than the cooldown at this hour, and the `jdx/mise-action` pin belongs to installed ETHOS,
not to this repository. What shows that 2026.12.4 installs and this repository's config parses under
it is the pair of hosted runs at the landed head, GitHub `47942208979` and GitLab `#21874`, with the
local pre-flight retained at `build/runtime/work/mise-2026.12.4/`.

## Goals / Non-Goals

**Goals:**

- The hosted CI installs the newest stable Mise that is at least 24 hours old at this Change's
  decision hour.
- The generated CI files follow from the declaration, with no hand edit and no projection drift.

**Non-Goals:**

- Not moving the `jdx/mise-action` pin: it belongs to installed ETHOS's model. It is reported, not
  changed.
- Not moving `http:ethos`: that is a product release, not the supply instruction.
- Not adding an automated bump: the owner's instruction is a decision to act on, not a job to
  schedule.

## Decisions

1. **2026.12.4 now, not 2026.12.5.** The cooldown is the owner's instruction, restated by the
   repository's `minimum_release_age`; 12.5 is eligible after 2026-12-08T11:23Z and can ride the
   next change without a special step.
2. **Change the declaration, regenerate the projection.** Editing the generated workflow by hand
   would fail the projection check and break the one-source rule.
3. **Record the action pin as a finding instead of bumping it.** Its owner is installed ETHOS's
   model; a local patch is the vendor-modification case the shared rules forbid.

## Risks / Trade-offs

- **A Mise 12.x breaking change reaching CI.** The hosted runs at the head install 12.4, parse this
  repository's config and pass; if CI fails later, reverting the one line is a bounded rollback.
- **The action stays behind until installed ETHOS moves it.** v5.3.0 is behind the action's newest
  release; the risk of staying is low and the fix is ETHOS's to schedule.

## Migration Plan

Land on `dev` and publish; the next CI run uses 2026.12.4 and the paired ETHOS release is untouched.
Rollback: set `mise_version` back to `2026.11.14` and regenerate.
