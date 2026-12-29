## Why

The second review of 2026-12-29 left three small opportunities that were
recorded but not applied in `apply-second-review-findings`:

- `docs/decisions/README.md:16` links the ETHOS docs registry at a hard-coded
  tag `v0.3.0-beta.3`, which repeats the mise pin in `.config/mise/config.toml`
  and went stale before.
- `docs/guides/README.md:25` defines the placeholders but does not say that a
  command introducing a new one adds its bullet in the same edit.
- `system/gates.toml:7-9` still restates the `skills` gate's expiry condition
  beside the verification requirement that owns it.

The configured OpenCodeReview scan (SuheAI `claude-code-opus-5-6`, 25 config files, 18
comments) was checked as well: its one high comment (`common` points to
`.config/ci/verification.cue`) is the path of the installed ETHOS common model
(`ethos/repository/policy/projections.py`, `resources/.config/ci/verification.cue`),
its Vale vocabulary comment does not reproduce (Vale flags no common term in a
test file), and most other comments concern ETHOS-generated CI files or
settings whose schema is ETHOS's; no further repository fix comes from it.

## What Changes

- `docs/decisions/README.md`: say that the tag in the ETHOS docs-registry link
  is the ETHOS pin in the Mise configuration and moves with it.
- `docs/guides/README.md`: add the rule that a command introducing an uppercase
  placeholder adds its bullet to the Identifiers list in the same edit.
- `system/gates.toml`: point the `skills` expiry comment at
  `openspec/specs/verification/spec.md` and state only that both proof sets
  list the gate while the condition holds.
- Record the change under `Unreleased`.

**BREAKING**: none.

Out of scope: the OpenCodeReview notes on ETHOS-generated CI files, `.ethos/*.toml` and
`.config/checks/ci-projection/policy.toml` (product schema or false positives);
the host Skill copy stays at `v11.2.0`.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None (`skip_specs: true`).

## Work duties

None.

## Impact

`docs/decisions/README.md`, `docs/guides/README.md`, `system/gates.toml`,
`CHANGELOG.md`.
